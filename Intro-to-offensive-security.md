# TryHackMe: Intro to Offensive Security

**Platform:** TryHackMe | **Room completed:** 100%

## Summary
An introductory room on offensive security: thinking like an attacker, in a safe and legal environment, to find weaknesses before real attackers do. The target is "FakeBank", a deliberately vulnerable banking web app running in a virtual desktop.

## What I did
1. Learned the difference between offensive security (simulating an attacker's actions) and defensive security.
2. Explored the FakeBank application and found my account details.
3. Used `dirb` from the terminal to scan the site for hidden pages, since leaving hidden pages publicly reachable is a common mistake.
4. Found a hidden admin page that allowed adding money to my account, used it, and confirmed the balance changed.

## Tools used
- `dirb` (directory brute-forcing)
- Browser and terminal in the TryHackMe virtual desktop

## What I learned
- Hiding a page is not the same as protecting it. Pages that are not linked can still be found by a simple scan.
- Admin functions need real access control, not just an unlisted URL.
- This was my first hands-on use of a hacking tool and a first step in understanding how web applications get compromised.
