<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Detailed Data Privacy & Consent Policy</title>

    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI",
                         Roboto, Helvetica, Arial, sans-serif;
        }

        body {
            background-color: #f4f1de;
            color: #2b2b2b;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            background-color: #f7f4e1;
            width: 100%;
            max-width: 650px;
            padding: 28px;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        h1 {
            font-size: 24px;
            text-align: center;
            margin-bottom: 8px;
            color: #1a1a1a;
        }

        .last-updated {
            font-size: 12px;
            text-align: center;
            color: #777;
            margin-bottom: 20px;
        }

        .subtitle {
            font-size: 14px;
            text-align: center;
            color: #555;
            margin-bottom: 24px;
            line-height: 1.4;
        }

        .section-title {
            font-size: 16px;
            font-weight: bold;
            margin-top: 20px;
            margin-bottom: 6px;
            color: #222;
            border-bottom: 2px solid #e0dbbc;
            padding-bottom: 4px;
        }

        p, li {
            font-size: 13px;
            line-height: 1.6;
            color: #444;
            margin-bottom: 10px;
        }

        ul {
            padding-left: 18px;
            margin-bottom: 14px;
        }

        li {
            margin-bottom: 6px;
        }

        .contact-box {
            background-color: #eee9d1;
            padding: 14px;
            border-radius: 6px;
            margin-top: 24px;
            font-size: 13px;
            text-align: center;
            border: 1px solid #dcd5b2;
        }

        .contact-box a {
            color: #0066cc;
            text-decoration: none;
        }

        .contact-box a:hover {
            text-decoration: underline;
        }

        .quit-btn {
            display: block;
            width: 100%;
            max-width: 220px;
            margin: 28px auto 0 auto;
            padding: 12px;
            background-color: #333;
            color: white;
            border: none;
            border-radius: 6px;
            font-size: 14px;
            font-weight: bold;
            cursor: pointer;
            text-align: center;
        }

        .quit-btn:active {
            background-color: #555;
        }
    </style>
</head>

<body>

    <div class="container">

        <h1>Data Privacy & Consent Terms</h1>

        <div class="last-updated">
            Effective Date: September 1, 2026
        </div>

        <p class="subtitle">
            Welcome to <strong>Touch and turn</strong>.
            We respect your privacy and are committed to protecting
            any information associated with your gameplay experience.
            This document provides a comprehensive explanation of
            our data collection practices.
        </p>

        <div class="section-title">
            1. Introduction & Scope
        </div>

        <p>
            This policy details how CDI Productions processes technical
            identifiers and data fields when you interact with
            Touch and turn. Our goal is to balance an optimized,
            secure gaming experience with full transparency and
            compliance regarding global privacy standards
            (such as GDPR and CCPA).
        </p>

        <div class="section-title">
            2. Firebase App Check & Security
        </div>

        <p>
            We implement Google Firebase App Check to safeguard our
            game infrastructure against abuse, unauthorized API calls,
            and fraudulent client modifications:
        </p>

        <ul>
            <li>
                <strong>Data Integrity:</strong>
                It verifies that traffic originates from the genuine,
                unmodified installation of Touch and turn.
            </li>

            <li>
                <strong>Protection:</strong>
                It shields our servers from distributed attacks and
                unauthorized database queries without tracking
                personal user profiling metrics.
            </li>
        </ul>

        <div class="section-title">
            3. Unity Ads & Monetization
        </div>

        <p>
            To keep Touch and turn accessible and support continuous
            content updates, we utilize Unity Ads:
        </p>

        <ul>
            <li>
                <strong>Personalized vs. Non-Personalized:</strong>
                Depending on your initial opt-in choice, Unity Ads may
                display tailored advertisements based on device
                identifiers or generic contextual ads.
            </li>

            <li>
                <strong>User Control:</strong>
                Your consent selections directly configure the ad
                mediation software development kit (SDK) to respect
                your local regional compliance tracking rules.
            </li>
        </ul>

        <div class="section-title">
            4. Unity In-App Purchases (IAP)
        </div>

        <p>
            As we expand Touch and turn, optional digital goods or
            upgrades may be introduced:
        </p>

        <ul>
            <li>
                <strong>Optional Play:</strong>
                In-app purchases are strictly optional and never
                mandatory to enjoy the core progression loops of
                the game.
            </li>

            <li>
                <strong>Secure Processing:</strong>
                Financial transactions and payment credentials are
                processed securely via the official app store
                providers (Apple or Google); we never directly store
                or handle credit card details on our local servers.
            </li>
        </ul>

        <div class="section-title">
            5. Unity Gaming Services & Diagnostics
        </div>

        <p>
            We leverage core features of Unity Gaming Services to
            maintain operational reliability:
        </p>

        <ul>
            <li>
                <strong>Performance & Analytics:</strong>
                Collects crash reports, performance anomalies, and
                telemetry data to fix bugs and enhance frame rates.
            </li>

            <li>
                <strong>Remote Configuration:</strong>
                Allows game balancing parameters to update dynamically
                without requiring complete software updates.
            </li>
        </ul>

        <div class="section-title">
            6. User Rights & Changing Preferences
        </div>

        <p>
            You retain full agency over your privacy settings.
            You may alter, update, or revoke your data consent choices
            at any time by accessing the privacy options or settings
            menu built directly into the game.
        </p>

        <div class="contact-box">
            <strong>Questions or Concerns?</strong><br>

            Reach out to our development team at:

            <a href="mailto:cdiproductions@outlook.com">
                cdiproductions@outlook.com
            </a>
        </div>

        <!-- CLOSE BUTTON -->
        <button
            class="quit-btn"
            type="button"
            onclick="closePrivacyPolicy()">
            Close
        </button>

    </div>

    <script>

        function closePrivacyPolicy() {

            /*
             * ANDROID
             *
             * Android native WebView exposes:
             *
             *     window.AndroidPrivacy.close()
             *
             */

            if (window.AndroidPrivacy &&
                typeof window.AndroidPrivacy.close === "function") {

                window.AndroidPrivacy.close();
                return;
            }


            /*
             * IOS
             *
             * iOS WKWebView exposes:
             *
             *     window.webkit.messageHandlers.closePrivacyPolicy
             *
             */

            if (window.webkit &&
                window.webkit.messageHandlers &&
                window.webkit.messageHandlers.closePrivacyPolicy) {

                window.webkit.messageHandlers
                    .closePrivacyPolicy
                    .postMessage("close");

                return;
            }


            /*
             * Browser fallback
             */

            try {
                window.close();
            }
            catch (e) {
                console.log(
                    "Unable to close Privacy Policy window."
                );
            }
        }

    </script>

</body>
</html>
