# RKA Companion 1.9.6

Goes with RKA Client 2.7.8.

- **Internet for staff.** An admin signed in to RKA Client can lift the website block in Chrome and Edge on that PC, without changing the Windows account. The background agent checks the admin PIN itself before it does.
- **The block always comes back:** when RKA Client locks or starts, after 3 minutes with no input, at the next Windows sign-in, or if RKA Client isn't running to watch it. The other lockdown settings stay on the whole time.
- Five wrong PINs stop the requests for 15 minutes. The PIN is never written to a log or a file.

57 self-test checks pass.
