# Google Health & Health Connect

Strivara supports two complementary ways to bring your Google and Android fitness data into your self-hosted log: **Google Health Cloud Sync** on Strivara Server and **Health Connect** in Strivara Mobile.

## Overview: Cloud Sync vs. Health Connect

You can use either option on its own or both together. The table below shows what each one does:

| Feature | Google Health Cloud Sync (Strivara Server) | Android Health Connect (Strivara Mobile) |
| --- | --- | --- |
| **Where it runs** | Automatically on your Strivara Server (24/7) | On your Android phone via the Strivara Mobile app |
| **Sync direction** | One-way: Google Health → Strivara | Two-way: Health Connect ↔ Strivara Mobile |
| **Workouts & GPS** | Workouts, GPS routes (TCX), heart rate, calories, distance, sport type, plus automatic noisy-GPS cleanup | Workouts, GPS routes, heart rate, steps, calories, and distance |
| **Daily health metrics** | Steps, sleep (duration & stages), resting heart rate (RHR), HRV, SpO2, respiration rate, skin temperature, weight / body fat / BMI | Workout-scoped metrics only (no sleep or daily vitals) |
| **Setup needed** | One-time Google Cloud project & OAuth setup | Grant Health Connect permissions on your phone |

!!! important "What Google Health does not sync (and data priority)"
    - **Blood pressure:** The Google Health Cloud API (v4) does **not** provide blood pressure readings. Use [OmroLog](health.md#blood-pressure) or manual entry in Strivara for blood pressure.
    - **Your other data is safe:** Strivara uses strict source priority (**Manual > OmroLog / Garmin > Google Health**). Google Health never overwrites readings you entered manually or synced from OmroLog or Garmin.

---

## Part 1: Google Health Cloud Sync (Step-by-Step)

This setup connects your Google / Fitbit account directly to your Strivara Server so workouts and daily health metrics sync automatically in the background. You only need to do this once.

### Before you start

Make sure you have:

1. **A linked Google / Fitbit account:** Your Fitbit or Google Health data must already be linked to your Google account.
2. **An HTTPS domain for Strivara:** Your Strivara Server must be reachable over **HTTPS** with a domain name (for example `https://strivara.example.com`) — or `http://localhost` for local testing. Google does **not** accept local IP addresses such as `http://192.168.1.50`.

### Step 1: Create a Google Cloud project

1. Open the [Google Cloud Console](https://console.cloud.google.com/) and sign in with your Google account.
2. Click the project selector in the top bar and choose **New Project**.
3. Give it a recognizable name (for example `Strivara Health Sync`) and click **Create**.
4. Make sure the new project is selected in the top bar before continuing.

![Creating a new Google Cloud project](assets/google-cloud-project.svg)

### Step 2: Enable the Google Health API

1. In the left menu, go to **APIs & Services → Library**.
2. Search for **Google Health API**.
3. Open it and click **Enable**.

### Step 3: Configure the OAuth Consent Screen & Publish

1. In the left menu, go to **APIs & Services → OAuth consent screen** (or **Google Auth platform → Branding / Audience**).
2. Choose **External** as the user type and click **Create**.
3. Fill in the required app details:
   - **App name:** e.g. `Strivara`
   - **User support email:** your email address
   - **App homepage URL:** `https://<your-strivara-domain>`
   - **Privacy policy URL:** `https://<your-strivara-domain>/privacy`
   - **Developer contact email:** your email address

!!! tip "Built-in privacy page"
    Your Strivara Server already serves a built-in privacy page at `/privacy` (`https://<your-strivara-domain>/privacy`). You do not need to host a separate website for it.

4. Save your changes, then go to **Audience** (or the **Publishing status** section) and click **Publish App** so the status changes from *Testing* to **In production**.

!!! warning "Critical: Always click Publish App!"
    If you leave your app in **Testing** mode, Google automatically expires your connection every **7 days**, and Strivara will disconnect with an `invalid_grant` error.
    
    Switching to **In production** keeps your connection permanent. For a private server with fewer than 100 users, you do **not** need to submit the app to Google for formal verification.

![Publishing the OAuth consent screen to In production](assets/google-oauth-publish.svg)

### Step 4: Add the 4 required permissions (Scopes)

1. Go to **Data Access** (or **Scopes** in the OAuth consent screen wizard) and click **Add or remove scopes**.
2. Add these **4 read-only scopes**:
   - `https://www.googleapis.com/auth/googlehealth.activity_and_fitness.readonly`
   - `https://www.googleapis.com/auth/googlehealth.location.readonly`
   - `https://www.googleapis.com/auth/googlehealth.sleep.readonly`
   - `https://www.googleapis.com/auth/googlehealth.health_metrics_and_measurements.readonly`

!!! warning "Watch out for `health_metrics_and_measurements.readonly`!"
    In Google Cloud Console's scope picker, `health_metrics_and_measurements.readonly` often **does not appear** in the top 20 visible items (sometimes only `writeonly` is shown).
    
    Scroll down to the **Manually add scopes** text box at the bottom, paste the full URL below, and click **Add to table**:
    ```text
    https://www.googleapis.com/auth/googlehealth.health_metrics_and_measurements.readonly
    ```
    Then click **Update** and **Save**.

![Adding all four Google Health scopes including Manually add scopes](assets/google-oauth-scopes.svg)

### Step 5: Create OAuth Client ID and Client Secret

1. In the left menu, go to **Clients** (or **APIs & Services → Credentials → Create Credentials → OAuth client ID**).
2. Set **Application type** to **Web application**.
3. Give it a name (for example `Strivara Server`).
4. Under **Authorized redirect URIs**, click **Add URI** and paste the exact callback URL for your server:
   ```text
   https://<your-strivara-domain>/google-health/callback
   ```
   *(You can also copy this exact URL directly from Strivara's Google Health Connect dialog.)*
5. Click **Create** and copy your **Client ID** and **Client Secret**.

![Creating the Web application OAuth client ID with callback URI](assets/google-oauth-client.svg)

### Step 6: Connect in Strivara

You can provide the Client ID and Client Secret in two ways:

- **Per-user (in the web UI):** Open **Settings → Integrations → Google Health → Connect** in Strivara, paste your Client ID and Client Secret into the form, and click **Connect**.
- **Server-wide (in `.env`):** If multiple people share your Strivara instance, the server admin can set `GOOGLE_HEALTH_CLIENT_ID` and `GOOGLE_HEALTH_CLIENT_SECRET` in `.env` so users only need to click **Connect** without creating their own Google Cloud credentials.

When Google's sign-in prompt opens:

1. If you see a screen saying **"Google hasn't verified this app"**, click **Advanced**, then click **Go to &lt;your-domain&gt; (unsafe)**.
   *(This warning is completely normal for a private self-hosted server that hasn't gone through Google's public app review.)*
2. Check **all** permission boxes on the consent screen so Strivara can read workouts, routes, sleep, and daily health metrics.
3. Click **Continue** to return to Strivara.

![Proceeding past the unverified app screen and granting all 4 permissions](assets/google-unverified-app.svg)

![Strivara Integrations page showing Google Health connected](assets/strivara-google-health-connected.svg)

---

## Part 2: Android Health Connect (Strivara Mobile)

If you use **Strivara Mobile** on Android, you can sync workouts directly between your phone's **Health Connect** and your Strivara Server.

### Setting up permissions

1. Open **Strivara Mobile** and go to the **Health** / **Device Access** settings.
2. Tap **Connect Health Connect** (if Health Connect is not installed yet on older Android versions, the app will prompt you to install it from Google Play).
3. In the Health Connect permission screen, grant access for **Workouts**, **Exercise routes**, **Heart rate**, **Distance**, **Calories** (active and total), **Steps**, and **Speed**.

### Two-way workout sync

- **Importing from Health Connect to Strivara:** Open the Health Sync screen to browse workouts from the last 30 days, select the ones you want, and import them. You can also turn on **Auto-sync on app resume** so new Health Connect workouts are picked up automatically when you open the app.
- **Exporting from Strivara Mobile to Health Connect:** Workouts you record directly in Strivara Mobile are automatically written to Health Connect (including sport type, title, GPS route, heart rate, calories, steps, and speed).

!!! note "How Strivara prevents duplicate workouts"
    Strivara Mobile remembers which recordings it already wrote to Health Connect so they are not written twice, and avoids echoing phone Health Connect aggregates back into Health Connect. On the server side, duplicate detection ensures the same workout is not imported twice if it arrives from multiple sources.

---

## Part 3: How Background Sync Works

Once Google Health Cloud Sync is connected, Strivara handles everything automatically:

- **Sync schedule:**
  - **Workouts:** checked every **60 minutes**.
  - **Daily health metrics** (steps, sleep, RHR, HRV, SpO2, respiration, skin temperature, weight): checked every **4 hours**.
  - **Manual backfill:** you can trigger a manual sync from the Integrations page for up to **365 days** of history.
- **Why a brand-new outdoor workout may take 1–2 hours to appear:**
  Fitbit and Google Health often save the workout summary first and finish attaching the GPS route later. Strivara uses a **2-hour GPS grace window** (`GPS_GRACE_WINDOW`): if a newly finished workout arrives without GPS points, Strivara waits up to 2 hours before importing it so you get the complete map and route instead of a GPS-less activity.
- **Noisy GPS track cleanup:**
  Watches such as the Fitbit Versa 4 or Polar devices can occasionally produce jittery GPS points. Strivara automatically cleans and smooths incoming Google Health TCX tracks during import.
- **Data priority:**
  Manual entries always take precedence, followed by OmroLog and Garmin, and finally Google Health (`Manual` > `OmroLog` / `Garmin` > `Google Health`).

---

## Part 4: Troubleshooting

| Problem | Cause | Solution |
| --- | --- | --- |
| **Disconnects after 7 days (`invalid_grant`)** | Your Google Cloud OAuth app is still in **Testing** mode, so Google expires refresh tokens after 7 days. | Open Google Cloud Console → **OAuth consent screen / Audience**, click **Publish App** (*In production*), then **Re-connect** in Strivara. |
| **`ACCOUNT_NOT_LINKED` error** | Your Google account does not have a linked Fitbit / Google Health profile yet. | Open the Fitbit or Google Health app on your phone, make sure your data is linked to the same Google account, then try connecting again. |
| **`redirect_uri_mismatch` error** | The callback URL in Google Cloud Console does not match your Strivara Server's public URL. | Check that **Authorized redirect URIs** in Google Cloud Console has `https://<your-strivara-domain>/google-health/callback` (exact scheme, domain, and no extra trailing slash), and verify `STRIVARA_HOST` in your server `.env`. |
| **Missing sleep or heart/health metrics (or scope warning badge)** | One or more of the 4 scopes (most often `sleep.readonly` or `health_metrics_and_measurements.readonly`) was not added or not checked during sign-in. | Make sure all 4 scopes are added in Google Cloud Console (using **Manually add scopes** if needed), then click **Re-connect** in Strivara and check every permission box. |
| **No blood pressure data appears** | Google Health Cloud API v4 does not expose blood pressure measurements. | Use [OmroLog](health.md#blood-pressure) or manual blood pressure entry in Strivara. |
