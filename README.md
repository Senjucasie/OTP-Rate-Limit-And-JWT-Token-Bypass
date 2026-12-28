# OTP Rate-Limit Bypass & JWT Signature Bypass

**Lab:** Hammer (TryHackMe) https://tryhackme.com/room/hammer
**Objective:** Footprint a web app, abuse a password-reset OTP flow to take over an account, then abuse the app's JWT verification to escalate to admin and read the flag.
**Outcome:** Completed. Got the account flag after the OTP brute force, then forged an admin JWT using a key file found on the box and read `/home/ubuntu/flag.txt`.

**Scripts:** [`OTPExploit.py`](./OTPExploit.py) — the threaded OTP brute-force script referenced below.

---

## Recon

I started by scanning the target IP (10.48.187.199 at the time). First I just tried hitting the IP directly in the browser, but that threw an error:

<!-- ![Browser error on initial visit](screenshot/01-browser-error.png) -->

So I ran a full port scan instead:

```
nmap -sV -T4 -p- 10.48.187.199
```

That turned up two open ports:

```
PORT     STATE SERVICE VERSION
22/tcp   open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.11 (Ubuntu Linux; protocol 2.0)
1337/tcp open  http    Apache httpd 2.4.41 ((Ubuntu))
```

SSH wasn't going to be useful without creds, so I focused on the web service on port 1337.

## Finding the login portal and enumerating directories

Port 1337 served a login page. I didn't have any credentials yet, so before trying anything on the login form itself I checked the page source for anything useful. There was a developer comment left in the HTML:

> Dev Note: Directory naming convention must be hmr_DIRECTORY_NAME

<!-- ![Dev comment found in page source](screenshot/02-dev-comment.png) -->

That's basically a hint telling you how the app's directories are named, so I used it to build a gobuster scan instead of fuzzing blind:

```
gobuster fuzz -u http://10.49.146.183:1337/hmr_FUZZ -w /usr/share/wordlists/dirb/common.txt -b 404
```

*(IP is different here from the recon step — the TryHackMe VPN assigns a new IP each time the machine resets, so this is the same box on a later session, not a different target.)*

This found four directories:

```
[Status=301] hmr_css
[Status=301] hmr_images
[Status=301] hmr_js
[Status=301] hmr_logs
```

`css`, `images` and `js` were dead ends, but `hmr_logs` had something useful sitting in it: an email address, `tester@hammer.thm`. That's a classic case of a log file being left somewhere web-accessible that it shouldn't be.

## Abusing the password reset / OTP flow

With a valid email, I went to the "forgot password" option and submitted `tester@hammer.thm`. The app confirmed the account exists and asked for a 4-digit OTP code to reset the password.

<!-- ![Forgot password / OTP prompt](screenshot/03-otp-prompt.png) -->

Four digits means only 10,000 possible codes, which is small enough to brute force if nothing stops you. So the real question was whether there was a rate limiter, and if so, how it worked.

I opened Burp Suite and intercepted the OTP submission request to look at the request/response and headers. Sending the same request repeatedly in Burp, I found the app cuts you off after 7 attempts. That's a very low ceiling for a 10,000-value search space, so I needed a way around it before brute forcing would be practical.

### Bypassing the rate limiter

I noticed the rate limiter looked like it was tracking requests by source IP, so I tried changing the `X-Forwarded-For` header on each request to see if the server trusted that header for identifying the client. It did — spoofing a different `X-Forwarded-For` value per request reset the limiter each time, which meant I could brute force the OTP without ever actually hitting the 7-attempt cap.

My first version of [`OTPExploit.py`](./OTPExploit.py) was single-threaded and could only get through about 1,600–1,800 requests in a 180-second window, since it waited for each response before sending the next request. That's too slow to realistically cover 10,000 codes, so I rebuilt it with a thread pool (`concurrent.futures.ThreadPoolExecutor`, 10 workers), so multiple OTP guesses could be in flight at once, each with its own spoofed `X-Forwarded-For` value. After switching to threads and reusing the same session, it could send around 10,000 requests in 60–80 seconds.

That got me the OTP, and from there I reset the password, logged in, and got the flag for that stage.

## Post-login: command execution and privilege escalation

After logging in, the app had a text box that looked like it accepted commands. Running `ls` returned a list of file/location names, but typing other commands directly into the box didn't work.

<!-- ![ls output after login](screenshot/04-ls-output.png) -->

Looking at what `ls` had revealed, one of the files was a key file, `188ade1.key`. I intercepted the command request in Burp Suite to see exactly how the app was structuring and sending that request, and worked out it was expecting a signed JWT rather than a raw command — and that the JWT's `kid` (key ID) header told the server which key file to use for verification.

<!-- ![JWT structure in Burp](screenshot/05-jwt-burp.png) -->

Since I could set `kid` myself, I pointed it at the location of `188ade1.key` — the same file `ls` had revealed — so the server would verify my forged token against a key I already had the contents of. The app was using HS256, so I took the string inside the key file as the HMAC secret, changed the JWT's user claim to `admin`, and signed it with that key. That worked: as admin I could run commands the normal-user token had been blocking, and from there I ran:

```
cat /home/ubuntu/flag.txt
```

## Lessons learned / remediation

A few things stood out as the real root causes here, not just "steps that worked":

- **Rate limiting based on a client-supplied header is not rate limiting.** The app trusted `X-Forwarded-For` as the identity for its attempt counter, so anyone could reset their own limit on demand. If you're behind a proxy, the actual limiter needs to key off something the client can't forge (account/session ID, or an IP taken only from the proxy's own connection, with `X-Forwarded-For` ignored unless it comes from a trusted proxy).
- **A 4-digit OTP is too small a space on its own.** Even with a working rate limiter, 10,000 possible values is brute-forceable quickly. OTPs like this need both length (6+ digits) and a short expiry, plus account lockout after a small number of failed attempts that can't be reset by spoofing headers.
- **Leaving a directory-naming convention in an HTML comment, and a log directory that's actually web-accessible, both leak information for free.** Dev comments and debug artifacts should never ship to production, and logs (especially ones containing user emails) should never be servable over HTTP.
- **Trusting a client-supplied `kid` header to pick the verification key is a classic JWT pitfall.** If an attacker can point `kid` at a file they can read (or write), they can control what key the server verifies against, which defeats the whole point of signing. `kid` values should be validated against a fixed, server-side allowlist of known keys — never used directly as a file path or identifier the client controls.
- **Exposing a signing key anywhere the app itself can read out (e.g. via a file-listing/command feature) compounds the above.** Signing keys need to be kept out of reach of any user-facing functionality, including debug/admin command interfaces.

## Tools used

nmap, gobuster, Burp Suite, Python (`requests`, `concurrent.futures`)
