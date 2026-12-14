---
layout: default
title: AI Travel Planner - Privacy Policy
---

# AI Travel Planner – Privacy Policy

**Last updated: December 7, 2026**

## 1. Introduction

AI Travel Planner is a travel-planning application developed and operated by Nour studio. It helps users create itineraries, discover places, save trips, and receive AI-generated travel suggestions.

This policy explains the information the application processes, how it is used, where it is stored, and which third-party services are involved.

## Account and Data Deletion

AI Travel Planner allows users to permanently delete their accounts and associated data directly from the application.

### How to Delete Your Account

1. Open the AI Travel Planner application.
2. Sign in to your account.
3. Open the Profile screen.
4. Select **Delete Account**.
5. Review the confirmation message and confirm the deletion.

The deletion request is sent to the application server. After successful deletion, the application signs the user out and clears saved trips and saved places from the device.

### Data Deleted

The account-deletion process removes the following server-side data:

- Account email and profile information.
- Authentication codes and security records.
- Server-side sessions.
- Daily chatbot usage records.
- Chat reports.

The application also removes the locally stored authentication token, saved trips, and saved places.

### Data Retention

The application does not intentionally retain the account records listed above after successful deletion. Data previously transmitted to third-party providers may remain subject to their respective retention and deletion policies.

### Need Help?

If you cannot access your account or need assistance with deletion, contact:

**Email:** noursnta23@gmail.com

## 2. Information We Process

Depending on the features you use, the application may process:

- **Account information:** Email address used for account verification and authentication.
- **Profile information:** Full name, age (optional), occupation, and country when provided by the user.
- **Authentication information:** One-time verification-code hashes, authentication security state, and hashed session tokens.
- **Travel information:** Destination, trip duration, budget, interests, preferred language, and information submitted to generate itineraries.
- **Saved information:** Saved trips and places, including place names, coordinates, destination, trip identifier, day, and save date.
- **Chat messages:** Messages submitted to the AI travel assistant and the responses it generates.
- **Chat reports:** When a user reports an AI answer, the reported answer and selected reason are stored to support review and service improvement.
- **Usage information:** Email address, usage date, and daily chatbot message count, used to enforce the daily message limit.
- **Language preference:** The user's selected application language.

The application does not currently request or store payment card numbers or CVV security codes.

## 3. How We Use Information

We use this information to:

- Verify users and provide account access.
- Maintain authenticated sessions and protect account access.
- Create travel itineraries based on submitted trip details.
- Search for points of interest based on destinations and interests.
- Generate AI-powered travel answers.
- Save and display trips and places on the user's device.
- Store profile details provided by the user.
- Enforce the daily chatbot message limit.
- Review reported AI answers.
- Provide application features and respond to technical errors.

## 4. AI Chatbot and Third-Party Services

Chatbot messages are sent to the Groq API for AI processing. The chatbot currently uses the `openai/gpt-oss-20b` model. The message submitted by the user is transmitted to Groq to generate a response.

The application also uses:

- **Geoapify:** Receives destination coordinates and selected place categories to find nearby points of interest.
- **OpenStreetMap Nominatim:** Receives destination search text to find destination coordinates.
- **Brevo email delivery:** Processes the email address and verification message needed to deliver login codes.

These providers process information according to their own terms and privacy policies. Their data-retention practices are governed by their respective policies.

## 5. Local Storage and Server Storage

**Stored locally on the device:**

- Saved trips and saved places.
- The selected application language.
- The authentication token, stored using Expo SecureStore.

**Stored on the application server:**

- Account email addresses.
- User profile information submitted through the profile screen.
- Hashed verification codes and authentication security information.
- Hashed session tokens and their associated email addresses.
- Daily chatbot usage records.
- Chat reports containing the reported answer and the selected reason.

The server stores verification-code hashes rather than the original codes. Session tokens are hashed before being stored.

Ordinary chatbot messages and generated answers are handled to produce the response and are not stored as persistent chat history by the inspected application code. However, an answer submitted through the report feature is stored with its report reason.

The server processes submitted trip and place-search requests to generate results. The inspected routes do not implement persistent server-side storage of submitted trip requests or generated itineraries.

## 6. Device Permissions

The inspected application source does not currently call device-location APIs or request GPS coordinates through Expo Location.

The application uses destination coordinates returned by its place-search services to display places and map information.

## 7. Analytics

The inspected application dependencies and configuration did not identify a dedicated analytics or crash-reporting service.

## 8. Data Security

The application uses:

- Email verification codes to authenticate users.
- Hashed verification codes and session tokens in server storage.
- Expo SecureStore for local authentication-token storage.
- Server-side authentication checks for protected endpoints.
- Account-level access checks for protected user data.

No method of electronic storage or transmission can be guaranteed to be completely secure.

## 9. Data Retention and User Controls

Users can edit the profile information they provide through the profile screen.

Saved trips and saved places are stored locally on the device and can be removed through the application's available controls.

Logging out removes the authentication token from the device. It does not delete saved trips, saved places, or the language preference.

Users can request account deletion through the application. The account-deletion endpoint removes the account's authentication codes, authentication security records, daily chatbot usage records, chat reports, profile information, and server-side sessions.

The application also clears saved trips and saved places from the device when account deletion completes successfully.

Information transmitted to third-party providers is subject to those providers' own retention and deletion practices.

## 10. Payments

The application does not currently provide payment processing and does not collect payment card numbers or CVV security codes.

If payment functionality is introduced in the future, it should use an appropriate payment provider and tokenization rather than storing raw card details in the application's database.

## 11. Changes to This Policy

This policy may be updated when application features, data practices, or third-party services change. The latest version should be made available through the application's official privacy-policy location.

## 12. Contact

For privacy-related questions, contact the developer:

**Developer:** Nour studio

**App Name:** AI Travel Planner

**Email:** noursnta23@gmail.com
