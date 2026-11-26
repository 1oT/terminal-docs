# Set up two-factor authentication (/account/set-up-two-factor-authentication)

Set up two-factor authentication (2FA) so a password alone isn't enough to sign in to Terminal. On 1oT Terminal, every user must set up 2FA.

## Before you start [#before-you-start]

- You have an authenticator app that supports time-based codes (TOTP), such as Google Authenticator, on your phone.

## Set up 2FA [#set-up-2fa]

Terminal asks you to set up 2FA the first time you sign in, or when you create your account.

1. Open your authenticator app and add a new account.
2. Scan the QR code Terminal shows, or enter the set-up key by hand.
3. In **Enter the 6-digit authentication code**, enter the code the app shows.
4. Select **Verify**.

Terminal shows **Two-factor authentication has been enabled**. From now on, after your password, Terminal asks for the **6-digit authentication code** from the app.

## Keep your backup codes [#keep-your-backup-codes]

Backup codes let you sign in if you lose your phone. Each code works once.

1. Select your profile icon, then **Settings**, and open the **Account** tab.
2. Under **Two-factor authentication (2FA)**, select **View backup codes**.
3. Select **Download codes** or **Print codes**, and keep them somewhere safe.

When you run low, select **Generate new codes**. The old codes then stop working. 

## Move 2FA to a new phone [#move-2fa-to-a-new-phone]

1. On the **Account** tab, under **Two-factor authentication (2FA)**, select **Reset QR code**.
2. Confirm, then scan the new QR code with the app on your new phone and enter the code.

The old phone's codes stop working.

## If you can't get a code [#if-you-cant-get-a-code]

On the sign-in page, select **Can't access your device?** and enter a backup code. If you have no backup codes, see [Recover access when your 2FA code doesn't work](/account/recover-access-when-your-2fa-code-doesnt-work).

## Related [#related]

- [Recover access when your 2FA code doesn't work](/account/recover-access-when-your-2fa-code-doesnt-work)
- [Reset your password](/account/reset-your-password)
- [Add or remove a user](/account/add-or-remove-a-user)