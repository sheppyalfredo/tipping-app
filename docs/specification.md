# Tipping App Specification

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
     * **If Customer**: Navigates to Customer Registration form. Fields required: Username/Handle, Password, Name (or Alias), Recovery Question 1, Recovery Answer 1, Recovery Question 2, Recovery Answer 2. Upon completion, an **Identicon-style avatar** is automatically generated based on their Username, and they navigate to the **Customer Flow**.
     * **If Barista**: Navigates to Barista Registration form. Fields required: Username/Handle, Password, Name (or Alias), Recovery Question 1, Recovery Answer 1, Recovery Question 2, Recovery Answer 2. Upon completion, an **Identicon-style avatar** is automatically generated based on their Username, and they navigate directly to the **Barista Home Screen**.

3. **Barista Home Screen**:

   * **Current Identity Display**: Prominently shows the barista's active identity for the shift. If "Location Anonymity" is enabled, this displays their generated avatar and their chosen anonymous public name (e.g., "Gentle Rose") so they can easily share it verbally with customers. If broadcasting publicly, it shows their real profile photo and name.
   * **Live Request Feed (Pings)**: A scrollable list of ephemeral customer requests (pings) organized chronologically. 
       * Each ping displays the customer's name, a timestamp, and their selected reason (e.g., "Ready to order", "Check please", "Ready to tip").
       * **One-Tap Clear**: Pings are designed to be easily swiped away or cleared with a single tap once the barista acknowledges them, keeping the feed clean during a rush.
       * **Block**: Each ping includes an option to block that customer, preventing them from sending further pings, viewing the barista's profile, or sending direct messages.
   * **Broadcasting State Control (Tri-State Toggle)**: A prominent control to manage the barista's active working status and visibility. 
     * **Location Prerequisite**: The Broadcast Location Selector (below) must have a location selected before this toggle can be turned on. If the barista attempts to switch from "Off Shift" to "Anonymous" or "Public" without a location selected, the app prompts them to choose a location first.
     * **"Anonymous Mode" (Default On Shift)**: The barista is on shift. Customers nearby see only the generated avatar and their anonymous public name (e.g., "Gentle Rose"). Approved followers see their anonymous follower name.
     * **"Public Mode"**: The barista is on shift. Everyone (strangers and followers) sees their real profile (Name and Photos).
     * **"Off Shift"**: The barista is off shift. Their location broadcast is instantly removed from the map/nearby lists, and their live feed is hidden.
   * **Broadcast Location Selector**: Sits adjacent to the Broadcasting State Control. Allows the barista to choose the exact coordinates they want to broadcast from. When starting a shift or updating their location, the app grabs this exactly **once** to prevent scary active tracking. They can choose:
     * **Current GPS Location**: (Default) Grabs the phone's live location at that exact moment.
     * **Select on Map**: Drop a pin manually.
     * **Enter Address**: Manually type in an address.
     * **Saved/Recent Locations**: Quick-select buttons for their most recently used manual locations (e.g., "Main Street Cafe") so they don't have to re-enter them every shift.
   * **Discovery Broadcast Radius (Slider)**: A slider allowing the barista to control how far their ping is broadcasted. The UI explicitly displays the text label for the 6 stops: **"The Room"** (~10m), **"The Building"** (~50m), **"The Neighborhood"** (~1 Mile), **"The City"** (~10 Miles), **"The State"**, and **"Anywhere"** (Global).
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
     * **Who Can Direct Message Me?**: A toggle to control inbox access:
       * **"Followers Only" (Default)**: Normal customers cannot send custom texts. Only approved followers have the active DM button.
       * **"Anyone"**: Open inbox. Messages from strangers go to a separate "Message Requests" folder where the barista must Accept or Delete them before the stranger knows they were read.
     * **Profile Visibility**: Choose who can find this profile (e.g., Public, Followers Only, No One). This setting takes absolute precedence.
     * **Schedule Visibility**: Choose who can see the upcoming schedule/workplace (e.g., Public, Followers Only, No One). Note: if the Profile is set to "No One", the schedule will also be hidden regardless of this setting.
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
     * **Direct Message**: Button that opens a direct chat thread with this specific barista. **Visibility of this button is dictated entirely by the Barista's "Who Can Direct Message Me?" setting** (e.g., it may be hidden if the customer is not an approved follower).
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
       * **Follower customer who follows the barista sees the Resolution**: When a barista's anonymous public name, the system resolves it to show the anonymous follower name instead.

---

## 8. Dual Subscription Model

The app monetizes both audiences: **Baristas** (Service Providers) and **Customers** (Service Seekers).

### Barista Tiers (Monetize "Reach & Brand")

| Feature | Free Barista | Premium Barista |
|---------|--------------|-----------------|
| **Broadcast Mode** | Locked to "Anonymous Mode" only | Unlocks "Public Mode" (real profile/photos) |
| **Broadcast Radius** | Max "The Building" (~50m) | Unlimited (Neighborhood, City, State, Anywhere) |
| **Receive Pings** | ✅ Unlimited | ✅ Unlimited |
| **Receive Tips** | ✅ Unlimited | ✅ Unlimited |
| **Photo Gallery** | ❌ Hidden | ✅ Visible in Public Mode |
| **Real Name to Strangers** | ❌ No | ✅ Yes |

### Customer Tiers (Monetize "Access & Connection")

| Feature | Free Customer | Premium Customer |
|---------|---------------|------------------|
| **Local Radar** | ✅ See anonymous avatars/hashes | ✅ See all |
| **Send Pings** | ✅ Unlimited | ✅ Unlimited |
| **Follow Requests** | ❌ Locked | ✅ Unlock to follow Baristas |
| **Favorites List** | ❌ Locked | ✅ Add Baristas to favorites |
| **View Schedule/Calendar** | ❌ Locked | ✅ See when Baristas work |
| **Direct Messages** | ❌ Locked | ✅ DM Baristas |

### Why This Works

- **Free tier** keeps the app useful: Baristas get tipped, Customers find someone to tip
- **Premium Barista**: Build a following, advertise to larger radius, earn more
- **Premium Customer**: Build relationships, DM ahead, know schedules

### Technical Implementation

- Subscription tier stored in `users` table: `barista_tier` ('free' | 'premium'), `customer_tier` ('free' | 'premium')
- Broadcast radius enforcement at database level
- Feature gates in React Native UI based on tier
- Apple/Google receipt tokens validate tier
