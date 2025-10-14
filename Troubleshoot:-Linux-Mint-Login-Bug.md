# Troubleshoot: Linux Mint Login Bug

**Date:** 10/10/2025

**Related Issue:** [#359 – Bug: Solve login or reinstall Linux Mint](https://github.com/3C-SCSU/Avatar/issues/359)

---

## Summary

This page documents the steps and reasoning behind resolving the Linux Mint login bug encountered in a Chromebook environment. The issue caused the system to skip the login prompt, automatically logging in or failing to show the expected user authentication screen. As part of the debugging effort for Issue #359 in the Avatar repository of 3C-SCSU, our team analyzed the LightDM configuration and system login manager behavior to identify misconfigurations that led to the problem.

---

## Root Cause

The problem was first narrowed down to the LightDM configuration, which controls the Linux Mint graphical login interface. Initial observations showed that:
- The system was bypassing the user login screen.
- Guest and automatic login options were enabled by default. We inspected the LightDM configuration file and identified two key lines contributing to the issue.

---

## Steps Taken to Resolve

1. **Opened the LightDM configuration file**  
   Path: `/etc/lightdm/lightdm.conf`

2. **Commented out the following lines:**

   ```ini
   # autologin-guest=false
   # autologin-user-timeout=0
   ```

   These lines were responsible for controlling automatic and guest logins.

<img src="https://raw.githubusercontent.com/benztranwot/Avatar-MinhQuanTran-Forked/refs/heads/feature/bug-fixed-bounty/bug-fixed/linux-mint-login/docs/images/commented-code.jpg" width="500" />

3. **Adjusted Login Manager settings (GUI):**

   - Enabled **“Allow manual login”**
   - Cleared saved **username** and **login delay** fields

<img src="https://raw.githubusercontent.com/benztranwot/Avatar-MinhQuanTran-Forked/refs/heads/feature/bug-fixed-bounty/bug-fixed/linux-mint-login/docs/images/login-window.jpg" width="500" />

4. **Rebooted the system** to verify the fix.

---

## Result

After applying these changes:

- The Chromebook now **requires a password** at every login.
- Automatic and guest logins are **disabled**.
- The login process works as intended without skipping authentication.

---

## Future Recommendations

- Double-check LightDM settings after OS updates or reinstallation.
- Consider adding a post-install script to enforce secure login defaults.
- Continue disabling password-based remote logins and use SSH keys for admin access.

---

## Files Modified

- `/etc/lightdm/lightdm.conf`
- System Settings → Login Window (manual login, username field cleared)

---

## Contributors

- [Evan Brisbin](https://github.com/brisbie)
- [Minh Quan Tran](https://github.com/benztranwot)
- [Artyom Megega](https://github.com/Artyom2222)

---

## References
[#359 – Bug: Solve login or reinstall Linux Mint](https://github.com/3C-SCSU/Avatar/issues/359)
