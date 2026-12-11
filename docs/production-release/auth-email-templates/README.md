# LifeOS Supabase Auth email templates

In **Supabase → Authentication → Email Templates**, open the matching template, copy the subject below, and paste the complete contents of its HTML file into **Body**. Use the approved production project for the release.

| Supabase template | Subject | HTML body |
| --- | --- | --- |
| Confirm sign up | Verify your email for LifeOS | [confirm-sign-up.html](./confirm-sign-up.html) |
| Invite user | You’re invited to LifeOS | [invite-user.html](./invite-user.html) |
| Magic link or OTP | Your LifeOS sign-in link | [magic-link.html](./magic-link.html) |
| Change email address | Confirm your LifeOS email change | [change-email-address.html](./change-email-address.html) |
| Reset password | Reset your LifeOS password | [reset-password.html](./reset-password.html) |
| Reauthentication | Your LifeOS security code | [reauthentication.html](./reauthentication.html) |

The emails use the navy, warm white, teal and serif headings from the LifeOS sign-in page. Each one references `https://lifeos.co.nz/assets/lifeos/logo-email.png` and keeps the LifeOS name visible as text. Before saving the branded versions, verify that the URL responds with HTTP 200 and Content-Type `image/png` after the frontend deploy.

Signup confirmation and reauthentication show `{{ .Token }}` as a code. The reset button uses the LifeOS recovery route and token hash. Invitation, magic sign-in and email change use Supabase’s supplied confirmation links. The personal release uses the existing owner invitation and keeps public signup disabled. Saving the email templates does not enable additional sign-in methods. [Supabase email template variables](https://supabase.com/docs/guides/auth/auth-email-templates#template-variables)

After the approved template save, use LifeOS to request a password reset for the owner account. Verify the delivered email shows the brand and opens the LifeOS password recovery form. Keep the reset link private.
