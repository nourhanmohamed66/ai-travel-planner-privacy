---
layout: default
title: AI Travel Planner - Privacy Policy
---

## Account and Data Deletion

You can request permanent account deletion in either of these ways:

**From the mobile application:**
1. Sign in to AI Travel Planner.
2. Open the Profile screen.
3. Select **Delete Account**.
4. Review the confirmation message and confirm.

After successful deletion, the server-side account data is deleted, and the application clears the local authentication token, saved trips, and saved places from the device.

**From the public web page:**

You can also use the [Account Deletion Page](https://cloudflare-worker.noursnta23.workers.dev/delete-account). Complete the email verification process to request deletion.

The web page deletes server-side account data but cannot access local application storage. Saved trips and saved places on your device may remain until you remove them in the application or clear its local data.

For deletion assistance, contact **noursnta23@gmail.com**.

---

# AI Travel Planner – Privacy Policy

**Last updated: December 23, 2026**

## 1. Introduction

AI Travel Planner is a travel-planning application that helps users explore destinations, discover places, create itineraries, save trips, and receive AI-generated travel suggestions.

This Privacy Policy explains what information the application processes, how it is used, where it is stored, and which third-party services are involved.

## 2. Information We Process

Depending on the features you use, the application may process:

- **Account information:** Your email address, used for account verification and authentication.
- **Profile information:** Your full name, age (optional), occupation, and country, if provided.
- **Authentication information:** Hashed one-time verification codes, authentication security records, and hashed session tokens.
- **Travel information:** Destinations, trip duration, budget, interests, preferred language, and other details submitted when creating travel plans.
- **Saved information:** Saved trips and places, including place names, coordinates, destinations, trip identifiers, and related details.
- **Chat messages:** Messages you send to the AI travel assistant and the responses it generates. Relevant recent conversation context may also be processed to generate a response.
- **Chat reports:** If you report an AI answer, the reported answer, selected reason, and associated account email are stored for review.
- **Usage information:** Account email, usage date, and daily chatbot message count, used to enforce daily usage limits.
- **Language preference:** Your selected application language.

The application does not currently process payment card numbers or CVV security codes.

## 3. How We Use Information

Information is processed to:

- Verify your identity and provide account access.
- Maintain authenticated sessions and protect accounts.
- Create travel itineraries based on submitted trip details.
- Search for destinations and points of interest.
- Generate AI-powered travel responses.
- Save and display trips and places on your device.
- Maintain profile information you choose to provide.
- Enforce daily chatbot usage limits.
- Review reported AI answers.
- Maintain and troubleshoot application functionality.

## 4. AI Processing and Third-Party Services

The AI travel assistant uses the Groq API with the `openai/gpt-oss-20b` model.

When you use the chatbot, your submitted message and relevant recent conversation context are transmitted to Groq for processing and response generation. Avoid submitting passwords, payment details, or other sensitive personal information in chatbot messages.

The application also uses the following external services:

- **Geoapify:** Destination text is sent to Geoapify to identify destination coordinates. Coordinates and selected place categories are then used for place discovery.
- **Brevo:** Your email address and verification message, including the one-time login code, are sent to Brevo to deliver authentication emails.
- **OpenStreetMap:** Map tiles may be requested from OpenStreetMap services to display maps. These requests may expose your IP address, requested map tiles, and standard technical request information to the map service.
- **unpkg:** The application may load map-related web resources from the unpkg content delivery network.

These providers operate under their own terms and privacy policies. Their data handling, retention, and deletion practices are governed by their respective policies. The application does not control their independent data-retention practices.

## 5. Local Storage and Server Storage

**Stored locally on your device:**

- Saved trips and saved places.
- Your selected application language.
- Your authentication token, stored using Expo SecureStore.

Saved travel information is associated with the signed-in account on the device.

**Stored on the application server (hosted on Cloudflare Workers and Cloudflare D1):**

- Account email addresses.
- Profile information you submit.
- Hashed verification codes and authentication security records.
- Hashed session tokens and associated account information.
- Daily chatbot usage records.
- Chat reports, including the reported answer, selected reason, and associated account email.

Verification codes and session tokens are stored as hashes rather than as their original values.

Ordinary chatbot messages and generated responses are processed to provide the service but are not stored as persistent chat history by the application server code. If you submit a chat report, the reported answer and reason are stored with the associated account email.

Submitted trip and place-search requests are processed to generate results. The application server does not implement persistent storage of submitted trip requests or generated itineraries.

## 6. Device Permissions and Location

The application does not currently request access to your device's GPS location.

Destination information and coordinates obtained through destination searches are used to find and display relevant places. This does not require access to your device's precise GPS location.

## 7. Analytics and Payments

The current application dependencies and configuration do not identify a dedicated analytics or crash-reporting service.

The application does not currently provide payment processing or collect payment card numbers or CVV security codes.

## 8. Data Security

The application uses security measures including:

- Email verification for account authentication.
- Hashed verification codes and session tokens in server storage.
- Expo SecureStore for local authentication-token storage.
- Authentication and session checks for protected server endpoints.
- Account-level access checks for protected user information.

These measures are intended to protect your information. However, no method of electronic storage or transmission can be guaranteed to be completely secure.

## 9. Data Retention and Your Choices

You can edit profile information through the application and remove saved trips and places using the available application controls.

Logging out removes the authentication token from your device. It does not automatically delete saved trips, saved places, or your language preference.

**Account deletion through the mobile application:**

When account deletion succeeds, the server removes the account's authentication codes, authentication security records, daily chatbot usage records, chat reports, profile information, and server-side sessions. The mobile application also removes the local authentication token and clears saved trips and saved places from the device. Your selected language preference is not cleared.

**Account deletion through the public web page:**

You can also request account deletion through the public account-deletion page. This process deletes the associated server-side account data after successful verification. Because the web page cannot access your device's application storage, saved trips and saved places stored locally on your device may remain until you remove them from the application or clear its local data.

Information already transmitted to third-party providers may remain subject to their own retention and deletion policies.

## 10. Children's Privacy

AI Travel Planner is not specifically directed at children. If you believe a child has provided personal information through the application, please contact the developer so the matter can be reviewed.

## 11. Changes to This Policy

This policy may be updated when application features, data practices, or third-party services change. The latest version will be made available through the application's official privacy-policy location.

## 12. Contact

**Developer:** Nour studio

**Application:** AI Travel Planner

For privacy-related questions, contact:

**Email:** noursnta23@gmail.com
