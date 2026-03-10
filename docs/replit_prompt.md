# Replit AI Master Prompt: Tipping App (GPS Version - V4)

**Instructions for AI Agent:**
I want to build a React Native (Expo) mobile cross-platform application with a Supabase (PostgreSQL) backend. 

Please read the following **Feature Specification** and **Technical Implementation Plan** carefully. Build the complete application step-by-step according to these specs. Begin by setting up the React Native Expo environment and defining the Supabase tables exactly as requested.

---

## Part 1: Feature Specification

1. **Login Screen**:
   * Fields: 
     * **Username/Handle**: Text input for user's unique anonymous identifier.
     * **Password**: Secure text input for user's password.
   * Buttons: 
     * **Log In**: Authenticates the user. Upon successful authentication, navigates directly to the respective home screen (**Barista Home Screen** or **Customer Flow**) based on the role selected during registration.
     * **Forgot Password**: Navigates to a Password Recovery flow (Enter Username -> Answer Account Recovery Questions or enter Recovery Key -> Set New Password).
     * **Create Account**: Navigates to the **Account Selection** screen to choose a role before signing up.

2. **Account Selection**:
   * Options: Customer or Barista
   * Flow: This screen occurs immediately after tapping "Create Account".
     * **If Customer**: Navigates to Customer Registration form. Fields required: Username/Handle, Password, Name (or Alias), Recovery Question 1 + Answer, Recovery Question 2 + Answer. Upon completion, an **Identicon-style avatar** is automatically generated based on their Username, and they navigate to the **Customer Flow**.
     * **If Barista**: Navigates to Barista Registration form. Fields required: Username/Handle, Password, Name (or Alias), Recovery Question 1 + Answer, Recovery Question 2 + Answer. Upon completion, an **Identicon-style avatar** is automatically generated based on their Username, and they navigate directly to the **Barista Home Screen**.

3. **Barista Home Screen**:
   * **Current Identity Display**: Prominently shows the barista's active identity for the shift. If "Location Anonymity" is enabled, this displays their generated avatar and their chosen anonymous public name (e.g., "Gentle Rose") so they can easily share it verbally with customers. If broadcasting publicly, it shows their real profile photo and name.
   * **Live Request Feed**: A scrollable list of customer requests (pings) organized chronologically. 
       * Each ping displays the customer's name, a timestamp, and their selected reason (e.g., "Ready to order", "Check please", "Ready to tip").
       * Tapping a request marks it as acknowledged/completed, removing it from the active feed.
       * **Block**: Each ping includes an option to block that customer, preventing them from sending further pings, viewing the barista's profile, or sending direct messages.
   * **Broadcasting State Control (Tri-State Toggle)**: A prominent control to manage the barista's active working status and visibility.
     * **Location Prerequisite**: The Broadcast Location Selector (below) must have a location selected before this toggle can be turned on. If the barista attempts to switch from "Off Shift" to "Anonymous" or "Public" without a location selected, the app prompts them to choose a location first.
     * **"Anonymous Mode" (Default On Shift)**: The barista is on shift. Customers nearby see only the generated avatar and their anonymous public name (e.g., "Gentle Rose"). Approved followers see their anonymous follower name.
     * **"Public Mode"**: The barista is on shift. Everyone (strangers and followers) sees their real profile (Name and Photos).
     * **"Off Shift"**: The barista is off shift. Their location broadcast is instantly removed from the map/nearby lists, and their live feed is hidden.
   * **Broadcast Location Selector**: Sits adjacent to the Broadcasting State Control. Allows the barista to choose the exact coordinates they want to broadcast from. They can choose:
     * **Current GPS Location**: (Default) Grabs the phone's live location at that exact moment.
     * **Select on Map**: Drop a pin manually.
     * **Enter Address**: Manually type in an address.
     * **Saved/Recent Locations**: Quick-select buttons for their most recently used manual locations (e.g., "Main Street Cafe") so they don't have to re-enter them every shift.
   * **Discovery Broadcast Radius (Slider)**: A slider allowing the barista to control how far their ping is broadcasted. It has 6 stops: **The Room** (~10m), **The Building** (~50m), **The Neighborhood** (~1 Mile), **The City** (~10 Miles), **The State**, and **Anywhere** (Global).
   * **System Notifications**: An icon (e.g., bell) that navigates to a Notifications list displaying system alerts and follower interactions. 
     * Tapping a specific "Follow Request" notification navigates the barista directly to the **Manage Network -> Followers** screen to accept/reject.
   * **Chat Interface / Inbox**: An icon (e.g., speech bubble) that navigates to the **Barista Inbox** screen.
     * **Barista Inbox**: Displays a list of active direct message threads with customers. Tapping a thread opens the full chat log where the barista can reply, clear the chat, or block the user. Blocked users cannot send pings or view the barista's profile.
   * **Shortcut to Settings**: A gear icon or profile avatar that navigates to the **Settings** screen.
   * **View Profile Button**: An option (perhaps tied to the avatar) that navigates to the **Barista Profile** screen.

4. **Barista Profile**:
   * **Public Information** (Visible to Customers):
     * **Name (or Alias)**
     * **Avatar**: The auto-generated Identicon.
     * **Photo Gallery (Optional)**: A section where the barista can upload one or more real photos of themselves.
     * **Bio**
     * **Schedule (Calendar UI)**: Displays a calendar visual representing upcoming shifts and the corresponding café location for each shift (visibility controlled in Settings).
   * **Controls/Actions** (For the Barista):
     * **Edit Profile**: Navigates to a sub-screen to update Name, Photo Gallery, Bio, and Schedule (including Workplaces).
     * **Manage Network**: Navigates to a sub-screen with two lists:
       * **Followers**: View, accept/reject incoming follow requests (with option to reject & block), and invite known customers to follow.
       * **Blocked Users**: View and unblock previously blocked customers. Blocked users cannot view the barista's profile, send pings, or send direct messages.
     * **Toggle: Allow Direct Messages from Strangers**: A simple toggle to control inbox access. If OFF (Default): "Followers Only." If ON: "Anyone" (Messages from strangers go to a separate "Message Requests" folder).
   * **Visibility Options**:
     * **Profile Visibility**: Choose who can find this profile (e.g., Public, Followers Only, No One). This setting takes absolute precedence. **Default: Followers Only**.
     * **Schedule Visibility**: Choose who can see the upcoming schedule/workplace (e.g., Public, Followers Only, No One). Note: if the Profile is set to "No One", the schedule will also be hidden regardless of this setting. **Default: Followers Only**.
     * **Location Anonymity Settings**: Manage the default behavior of the **Broadcasting State Control** (e.g., whether to default to Anonymous Mode or Public Mode when starting a shift).
   * **Navigation**:
     * **Back Button**: Returns to the **Barista Home Screen**.

5. **Settings**:
   * **Account Management**:
     * **Edit Profile**: Shortcut to the profile editing screen.
     * **Manage Subscription**: Navigates to a subscription management screen (e.g., billing portal or in-app purchases).
   * **Privacy & Visibility**:
     * **Visibility Options**: Central location to manage both **Profile Visibility** and **Schedule Visibility**.
     * **Location Discovery Features**: Enable/disable the app's ability to use GPS coordinates entirely.
   * **App Preferences**:
     * **Default Shift Status**: Manage the default broadcast state and radius values.
     * **Notifications**: Configure push notification preferences with specific toggles:
       * **New Pings (Service Requests)**: On/Off
       * **Direct Messages**: On/Off
       * **Network (Follows & Favorites)**: On/Off
       * **System Alerts**: On/Off
   * **Log Out**: Terminates the session and returns to the **Login Screen**.

6. **Customer Flow**:
   * **Home/Discovery Screen (Local Radar Component)**:
     * **Settings/Profile Icon**: A gear or avatar icon that navigates to the **Customer Settings** screen.
     * **Customer Inbox Icon**: An icon that navigates to a centralized list of all active direct message threads with baristas.
     * **General Signal (Pulsating Screen)**: A quick-access option to activate a general "seeking service" beacon. This creates a pulsating visual effect on the screen that any nearby barista can see.
     * **Customer Search Radius (Slider)**: A slider that dictates how far the customer is looking for baristas. The UI explicitly displays the text label for the 6 stops: **"The Room"** (~10m), **"The Building"** (~50m), **"The Neighborhood"** (~1 Mile), **"The City"** (~10 Miles), **"The State"**, and **"Anywhere"** (Global). *Note: The database will always respect the stricter of the two radiuses (the Customer's Search Radius vs. the Barista's Broadcast Radius) for privacy.*
     * **Find a Barista**: Displays active baristas currently on shift within the selected radius:
       * **Nearby Location List**: Uses the one-time GPS ping to detect baristas within the chosen Search Radius. Displays a list of detected baristas with the time their location was last broadcast.
         * Customers can manually clear individual baristas from this list or clear the entire list.
       * **Search**: Manual name lookup (Displays an "On Shift" indicator if the barista is currently working).
       * **Favorites/Following**: Quick access to previously "followed" baristas (Displays an "On Shift" indicator if the barista is currently working).
       * **Network Alerts**: Notifications for follow requests from Baristas (Customer can Accept, Reject, or Reject & Block).
   * **Barista Interaction Screen** (after selecting a specific barista from the Find list):
     * **View Profile**: See the barista's public info. If the customer is a stranger discovering them via the Nearby Location List, they will only see the anonymous public name (e.g., "Gentle Rose") and a generated avatar. The profile displays a prominent "On Shift" indicator if the barista is currently working.
     * **Follow Request**: Option to send a request to follow the obscured Barista (Barista must approve). If approved, their real profile is revealed for all future interactions.
     * **Favorite Barista**: Option to quickly add this barista to the customer's "Favorites/Following" list for easy access later (does not require Barista approval, unlike a Follow Request which breaks anonymity).
     * **Direct Signal for Service (Ping)**: A prominent button to send a request directly to this specific barista. This action does not involve money transfer.
       * When tapped, the customer selects the delivery method:
         * **Send to Live Request Feed**: Sends a digital ping to the barista's feed.
         * **Direct Visual Signal**: Displays a pulsating visual effect on the customer's screen with a distinct color scheme, the barista's name, and their avatar.
         * **Both**: Sends the digital ping AND activates the visual signal.
       * If sending to the feed, the customer selects a quick reason for the ping (e.g., "Ready to order", "Check please", "Ready to tip"). 
       * After sending to the feed, the screen displays a status indicator (e.g., "Ping Sent", updating to "Acknowledged" when the barista clears it).
     * **Direct Message** (If enabled by barista): Button that opens a direct chat thread with this specific barista.
   * **Customer Settings / Profile** (Accessed from Home Screen): 
     * Edit basic profile (Name/Alias, Username, Custom Photo upload to replace Identicon) and manage app preferences.
     * **Manage Favorites/Following**: View and remove baristas they currently have favorited or follow. When a customer removes a "followed" barista, it is automatically reflected in the Barista's "Followers" list, and a system notification is sent to the Barista.

7. **Architecture & Monetization**:
   * **Cross-Platform**: The app will be available natively on both **iOS (Apple App Store)** and **Android (Google Play Store)**.
   * **Anonymous Subscriptions**: To maintain user anonymity while processing payments:
     * Subscriptions/Premium features will be handled via standard **In-App Purchases** using Apple and Google's respective billing systems.
     * The backend infrastructure will only store an anonymous receipt token verifying the subscription status tied to the user's random app ID. No personal billing information will ever touch the app's databases.
   * **Lost Accounts & Restoring Purchases**: Because accounts are anonymous, if a user forgets their password and cannot recover it via the recovery method, they simply create a new free account. 
     * The app **must** include a "Restore Purchases" button in the Settings. When tapped, the app checks the device's native Apple/Google account for active subscriptions and seamlessly attaches that premium status to the *new* anonymous app ID.
   * **Profile Data Privacy (Standard Server Storage & Location Anonymity)**:
     * Profile data (Name, Photo, Bio) is stored standardly on the backend server (no zero-knowledge encryption), allowing for fast global name searches if the barista's visibility allows it.
     * **Location Broadcast Tri-State**: The barista can choose to broadcast their public profile (Public Mode), opt into Location Anonymity (Anonymous Mode), or vanish completely (Off Shift).
     * **Location Anonymity (If Enabled)**: The app generates a temporary, rotating anonymous ID for the broadcast.
     * **Anonymous Names**: 
       * **Baristas** have two anonymous names: 
         * **Anonymous Public Name** - shown to strangers
         * **Anonymous Follower Name** - shown to followers
         * Baristas can create custom names OR have the system generate random names by combining one adjective from barista_adjectives.txt and one noun from barista_nouns.txt
       * **Customers** have one anonymous name:
         * **Anonymous Public Name** - shown to baristas
         * Customers can create custom names OR have the system generate random names by combining one adjective from customer_adjectives.txt and one noun from customer_nouns.txt
       * **Hidden UUID**: A random UUID is appended to each anonymous name for internal tracking (not visible to users). The lookup key is "{name}-{uuid}" ensuring uniqueness even with duplicate display names. UUID is per-name (barista's public and follower names each have their own UUID).
       * **Lookup**: The system uses "{anonymous_name}-{uuid}" as the lookup key to find the user ID. Duplicate anonymous names are allowed.
       * **Avatar**: Generated by hashing the anonymous name (similar to GitHub's identicon)
       * **Follower Resolution**: When a follower customer sees a barista's anonymous public name, the system resolves it to show the anonymous follower name instead.

---

## Part 2: Technical Architecture Plan

### 1. Database Schema (Supabase / PostgreSQL)

We will use a relational database structure. The core tables are defined below.

#### `users`
Stores all account information for both Customers and Baristas.
* `id` (UUID, Primary Key)
* `role` (String: 'customer' or 'barista')
* `username` (String, Unique) - The anonymous handle used for login and identification.
* `password_hash` (String) - Managed by Supabase Auth.
* `name_alias` (String) - The mutable display name.
* `avatar_url` (String) - URL to the auto-generated Identicon or custom uploaded photo.
* `bio` (Text, Nullable) - Barista only.
* `photo_gallery_urls` (Array of Strings, Nullable) - Barista only.
* `broadcast_status` (String: 'anonymous', 'public', 'off') - Barista only. Default: 'off'.
* `broadcast_radius` (Integer) - Barista only. The radius in meters. Maps to UI text: 10 ('The Room'), 50 ('The Building'), 1600 ('The Neighborhood'), 16000 ('The City'), 400000 ('The State'), 10000000 ('Anywhere'). Default: 10.
* `last_known_location` (Geography Point, Nullable) - Stores the one-time GPS coordinate ping.
* `last_location_update_at` (Timestamp, Nullable)
* `profile_visibility` (String: 'public', 'followers', 'none') - Default: 'followers'.
* `schedule_visibility` (String: 'public', 'followers', 'none') - Default: 'followers'.
* `allow_stranger_dms` (Boolean) - Default: false.
* `notify_pings` (Boolean) - Default: true.
* `notify_messages` (Boolean) - Default: true.
* `notify_network` (Boolean) - Default: true.
* `notify_system` (Boolean) - Default: true.
* `barista_tier` (String: 'free', 'premium') - Default: 'free'. Controls broadcast mode and radius limits.
* `customer_tier` (String: 'free', 'premium') - Default: 'free'. Controls follow, favorites, DM, schedule access.
* `recovery_question_1` (String) - User's first recovery question.
* `recovery_answer_1_hash` (String) - Hash of the answer to recovery question 1.
* `recovery_question_2` (String) - User's second recovery question.
* `recovery_answer_2_hash` (String) - Hash of the answer to recovery question 2.
* `created_at` (Timestamp)

#### `anonymous_names`
Maps anonymous names to user IDs for resolution.
* `id` (UUID, Primary Key)
* `user_id` (UUID, Foreign Key -> users.id) - The real user ID
* `anonymous_name` (String) - The display name (e.g., "Gentle Rose")
* `name_uuid` (UUID) - The hidden UUID for uniqueness
* `lookup_key` (String) - The full key: "{anonymous_name}-{name_uuid}" (unique, indexed)
* `name_type` (String: 'public', 'follower') - Whether this is a public or follower name
* `role` (String: 'barista', 'customer') - The user's role
* `created_at` (Timestamp)

#### `follows`
Manages the relationship between Customers and Baristas (both Favorites and approved Follows).
* `id` (UUID, Primary Key)
* `customer_id` (UUID, Foreign Key -> users.id)
* `barista_id` (UUID, Foreign Key -> users.id)
* `status` (String: 'pending', 'approved', 'rejected', 'blocked', 'favorited') 
* `created_at` (Timestamp)

#### `pings` (Live Request Feed)
Stores the ephemeral notifications sent from Customers to Baristas.
* `id` (UUID, Primary Key)
* `barista_id` (UUID, Foreign Key -> users.id)
* `customer_id` (UUID, Foreign Key -> users.id)
* `reason` (String) - e.g., 'Ready to order', 'Check please'.
* `status` (String: 'active', 'acknowledged')
* `created_at` (Timestamp)

#### `messages`
Stores direct messages between users.
* `id` (UUID, Primary Key)
* `sender_id` (UUID, Foreign Key -> users.id)
* `receiver_id` (UUID, Foreign Key -> users.id)
* `content` (Text)
* `is_read` (Boolean) - Default: false.
* `created_at` (Timestamp)

#### `shifts` (Schedules)
Stores the barista's upcoming schedule and workplace locations.
* `id` (UUID, Primary Key)
* `barista_id` (UUID, Foreign Key -> users.id)
* `start_time` (Timestamp)
* `end_time` (Timestamp)
* `workplace_name` (String)

#### `saved_locations`
Stores a barista's manually created locations for quick access.
* `id` (UUID, Primary Key)
* `barista_id` (UUID, Foreign Key -> users.id)
* `name` (String) - e.g., 'Main Street Cafe', 'Food Truck (Downtown)'
* `coordinates` (Geography Point)
* `created_at` (Timestamp)

---

### 2. React Native Component Hierarchy

The app will use `React Navigation` with a combination of Stack and Tab navigators depending on the user's role.

#### Authentication Stack (Role Agnostic)
* `LoginScreen`
* `AccountSelectionScreen`
* `CustomerRegistrationScreen`
* `BaristaRegistrationScreen`
* `PasswordRecoveryScreen`

#### Customer Tab Navigator (Bottom Tabs)
* **Discovery Tab** (Local Radar)
  * `CustomerHomeScreen` (General Signal, Customer Search Radius Slider, Nearby Location List, Search, On-Shift Indicators)
  * `BaristaInteractionModal` (View Profile with On-Shift Indicator, Ping, Follow/Favorite)
* **Inbox Tab**
  * `CustomerInboxScreen` (List of threads)
  * `ChatThreadScreen` (Active messaging)
* **Settings Tab**
  * `CustomerSettingsScreen`
  * `ManageFavoritesScreen`

#### Barista Tab Navigator (Bottom Tabs)
* **Shift Tab**
  * `BaristaHomeScreen` (Identity Display, Live Request Feed, Tri-State Broadcast Control, Broadcast Location Selector, Discovery Broadcast Radius Slider)
  * `LocationSelectionModal` (Map View, Address Bar, Saved Locations List)
* **Inbox Tab**
  * `BaristaInboxScreen` (List of threads)
  * `ChatThreadScreen` (Active messaging)
* **Profile Tab**
  * `BaristaProfileScreen` (Public view of themselves)
  * `EditProfileScreen` (Update Name, Bio, Photos)
  * `ManageNetworkScreen` (Followers & Blocked requests)
* **Settings Tab**
  * `BaristaSettingsScreen` (Visibility toggles, subscriptions)

---

### 3. State Management & Geolocation Integrations

#### State Management (Zustand or Recoil)
We will use a lightweight state manager (like Zustand) to handle global app state, rather than prop-drilling or complex Redux setups.
* `authStore`: holds the current user's JWT, role (`customer` | `barista`), and basic profile data.
* `shiftStore`: (Barista only) watches the `broadcast_status` string, `broadcast_radius` integer, and the active `anonymous_id`.
* `locationStore`: holds the state of the GPS permission (`hasPermission`, `currentCoordinates`) and the Customer's `search_radius`.

#### Geolocation Integration (`expo-location` & Supabase PostGIS)
**The Challenge:** React Native needs to interact with native GPS hardware while maintaining privacy and low battery usage, alongside manual location overrides.
* **Broadcasting (Barista):** When `broadcast_status` is changed from 'off' to 'anonymous' or 'public', the app determines the broadcast coordinates (either via a one-time `expo-location` GPS grab, or a selected manual/saved location). It patches the Supabase `users.last_known_location` field as a PostGIS Point. It DOES NOT actively track the barista in the background.
* **Scanning (Customer):** When the customer opens the Discovery screen, the app grabs their coordinates exactly **once**. 
* **Resolution Logic:** 
  1. Customer app queries Supabase using PostGIS, applying LEAST() to dynamically compare the Barista's radius vs the Customer's radius: `SELECT * FROM users WHERE broadcast_status IN ('anonymous', 'public') AND ST_DWithin(last_known_location, [Customer_Lat, Customer_Lon], LEAST(broadcast_radius, [Customer_Search_Radius]))`.
  2. If the barista's `broadcast_status` is 'public', or if the customer is in their `follows` table, show real details. 
  3. If not ('anonymous' status for a stranger), look up the anonymous public name in the anonymous_names table and display it along with the generated avatar based on hashing that name.

---

---
**Subscription Model**: Use `barista_tier` and `customer_tier` fields to gate premium features:
- **Free Barista**: Anonymous Mode only, max 50m radius
- **Premium Barista**: Public Mode, unlimited radius  
- **Free Customer**: Radar + Pings only
- **Premium Customer**: Follow, Favorites, DM, Schedule access

