# 📱 Mobile Phone Alerts Setup (ntfy.sh)

Phone alerts use [ntfy.sh](https://ntfy.sh), an open-source, completely anonymous, and account-free notification service. You do not need to register, provide an email, or pay for any service.

---

## Step 1: Install the Free `ntfy` App
- **Android:** Download `ntfy` from the [Google Play Store](https://play.google.com/store/apps/details?id=io.heckel.ntfy) or [F-Droid](https://f-droid.org/en/packages/io.heckel.ntfy/).
- **iOS:** Download `ntfy` from the [Apple App Store](https://apps.apple.com/app/ntfy/id1625396347).

---

## Step 2: Method A — 1-Click Android Backup Import (Recommended)

To make phone setup completely effortless, Overwatch Match Alert automatically generates an importable configuration backup file that pre-configures your exact private topic, instant delivery, and persistent background connection.

### On Your PC:
1. In the Overwatch Match Alert system tray menu, check **"Phone Alerts (ntfy.sh)"** (or click **"Generate Android Backup..."**).
2. The app generates `ntfy_android_backup.json` inside your App Data folder (`C:\Users\<YourUser>\.ow_notifier\`) and automatically opens Windows Explorer with the file selected.
3. Transfer `ntfy_android_backup.json` to your phone (via USB cable, Google Drive, email, Discord, or messaging apps).

---

### On Your Android Phone:

#### 1. Open ntfy Settings
Open the `ntfy` app, tap the **three dots (⋮)** in the top-right corner, and select **Settings**.

<img src="Screenshot_20261001_233913_ntfy.png" width="340" alt="Step 1 - Open Settings" />

---

#### 2. Select "Restore from file"
Scroll down to the **Backup & Restore** section and tap **Restore from file**.

<img src="Screenshot_20261001_233925_ntfy.png" width="340" alt="Step 2 - Restore from file" />

---

#### 3. Select the Backup File
In your phone's file picker, navigate to where you saved the transferred file and tap `ntfy_android_backup.json`.

<img src="Screenshot_20261001_233933_Files.png" width="340" alt="Step 3 - Select Backup File" />

---

#### 4. Confirm Subscription Appears
You will now see **Overwatch Match Alert** listed on your home screen under Subscribed Topics.

<img src="Screenshot_20261001_233941_ntfy.png" width="340" alt="Step 4 - Subscribed Topics" />

---

#### 5. Verify "Instant Delivery"
Tap on the **Overwatch Match Alert** subscription, then tap the gear icon in the top-right corner. Confirm that **Instant delivery** is toggled **ON**. This ensures notifications wake up your device instantly when the screen is locked.

<img src="Screenshot_20261001_233948_ntfy.png" width="340" alt="Step 5 - Instant Delivery" />

---

#### 6. Test Your Setup
Right-click the PC system tray icon and click **Test Phone Alert**. Your phone will immediately ring and display the custom Overwatch notification with the flat logo!

---

## Method B — Manual Topic Setup (Alternative)

If you prefer not to transfer files:
1. In the PC tray menu, click **Copy Topic: `ow_alert_xxxxxxxx`**.
2. Open the `ntfy` app on your phone.
3. Tap the **+** (plus button) in the bottom-right corner.
4. Paste your unique topic name into the **Topic name** field.
5. Tap **Subscribe**.
6. Open the subscription settings and enable **Instant delivery**.

---

## Android Battery Optimization Tip
To prevent Android from putting `ntfy` to sleep when your phone has been sitting idle on your desk:
1. Go to your phone's **Settings → Apps → ntfy**.
2. Tap **Battery**.
3. Set it to **Unrestricted** (or "Don't optimize").
