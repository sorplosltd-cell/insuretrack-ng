InsureTrack NG — Field Geo-Tracking & AI Sales Enablement Hub

InsureTrack NG is a mobile-first field operations, anti-falsification geo-tracking, and AI sales enablement web application built specifically for insurance sales marketers operating across Lagos and Nigeria.

It equips field agents visiting motor parks, bus terminals, and commercial hubs with real-time GPS verification, tamper-proof watermarked photo proof, voice-recorded meeting minutes, AI-assisted closing strategies, and scannable customer referral stickers.

🚀 Key Features

1. Anti-Falsification & Real-Time WAT Shift Clocking

Live Lagos Time (WAT): Synchronized to Africa/Lagos (West Africa Time) to enforce and monitor standard 08:00 AM – 06:00 PM field shifts.

GPS Clock-In / Clock-Out: Captures exact geographic coordinates and satellite accuracy radius at shift start and end.

Supervisor Audit Trail: Immutable chronological log of every check-in, lead encounter, photo capture, and barcode issuance to eliminate falsified field reports.

2. Live Geo-Tracking & Nigerian Hub Radar

Interactive Field Map: Powered by Leaflet.js to visualize marketer movement routes and geofenced stops.

Device GPS + Nigeria Hub Simulator: Supports real mobile GPS hardware as well as instant testing across major commercial parks (Oshodi Transport Interchange, Ojota Motor Park, Ikeja Along, Mile 2, Lekki Phase 1, Ojodu Berger, Abuja Utako, and Port Harcourt Waterlines).

3. Tamper-Proof Watermarked Photo Verification

Captures live photos via the smartphone camera or file upload.

Automatically burns the Car Park Name, GPS Coordinates, Marketer ID, and WAT Timestamp onto the bottom of every image so photos cannot be reused or faked.

4. Encounter Voice Recorder & AI Meeting Minutes

Built-in browser audio recorder (MediaRecorder) with live speech-to-text transcription support.

Summarizes raw customer conversations into structured Minutes of the Meeting (Venue, Customer Pain Point, and Agreed Action).

5. Embedded AI Field Sales Closer

Delivers tailored Nigerian motor-park persuasion pitches, objection-handling scripts (e.g., countering unverified roadside papers using live NIID *565*11# verification), and closing hooks.

6. Customer Referral Sticker & Barcode/QR Studio

Generates high-contrast, printable windshield/bumper decals for Closed-Won customers.

Embeds both a 2D QR Code and a 1D Code-128 Barcode tied to the customer and marketer ID, allowing drivers and SME owners to refer fellow prospects for renewal rewards.

📂 Repository Structure

insuretrack-ng/
├── index.html      # Complete single-file application (UI, Leaflet Map, Camera/Audio, Barcode/QR, AI Logic)
└── README.md       # Project documentation and deployment guide


🌐 Deploying Live for Field Marketers (GitHub Pages)

Because mobile browsers require HTTPS to access device GPS, camera, and microphone sensors, hosting via GitHub Pages is recommended:

Upload index.html and README.md to your GitHub repository (sorplosltd@gmail.com).

Open the repository on GitHub and navigate to Settings → Pages.

Under Build and deployment, set Source to Deploy from a branch.

Select the main branch and / (root) folder, then click Save.

Share the generated https://<your-username>.github.io/insuretrack-ng/ URL with your field marketers.

🤖 Enabling Live Gemini AI Responses (Optional)

The app includes built-in smart fallback scripts so it works out of the box with zero configuration. To connect live Google Gemini responses for custom AI meeting minutes and dynamic objection handling, define your API key before the main script in index.html:

<script>
  window.GEMINI_API_KEY = "YOUR_GOOGLE_GEMINI_API_KEY";
</script>


📱 Field Marketer Daily Workflow

08:00 AM – 09:00 AM: Arrive at the first assigned hub and tap GPS Clock-In.

At the Car Park: Pin the hub location, snap a watermarked photo of the vehicle/shop, and record the customer pitch.

Review AI Minutes & Coach: Generate structured meeting minutes or check the Leads & AI Sales Coach tab for closing rebuttals.

Close & Issue Decal: Mark won deals as Closed - Won to generate and download/print the customer's Referral QR & Barcode Sticker.

05:00 PM – 06:00 PM: Tap GPS Clock-Out to seal the daily supervisor audit log.
