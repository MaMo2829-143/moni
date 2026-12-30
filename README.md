# CampusPulse (Flutter Android App)

Phase 1 contains all **17 screens** matching the CampusPulse Stitch design, complete with shared theme, responsive layout (tested down to `360×640`), Riverpod state, `go_router` navigation, generated mascot & club banner images, QR code pass & scanner UI, sample data, and the Phase 2 Supabase SQL migration.

## Screens Included (17 / 17)
1. Welcome (`/welcome`)
2. Register (`/register`) — with disabled `Continue with CampusID` (`Coming soon`)
3. Email OTP Verification — 6-digit (`/verify-otp`)
4. Login (`/login`)
5. Forgot Password (`/forgot-password`)
6. Interest Selection (`/interests`)
7. Discover Clubs (`/discover`)
8. Club Details (`/clubs/:clubId`)
9. Upcoming Events (`/events`)
10. QR Attendance (`/attendance/:eventId`) — Student pass (`qr_flutter`) + Admin scanner (`mobile_scanner`)
11. Set Reminder (`/events/:eventId/reminder`)
12. Live Meeting Alert (`/events/:eventId/live`)
13. Club Chat (`/clubs/:clubId/chat`)
14. My Clubs (`/my-clubs`)
15. Student Profile (`/profile`)
16. Logout (`/logout`)
17. Achievement Badges (`/badges`)

## Run Phase 1 Locally (Step by Step)

1. **Generate the Android platform folder** (if not yet generated):
   ```powershell
   flutter create --platforms=android --org com.campuspulse .
   ```
2. **Fetch packages**:
   ```powershell
   flutter pub get
   ```
3. **Run analyzer & widget tests**:
   ```powershell
   flutter analyze
   flutter test
   ```
4. **Run on an Android emulator or connected device**:
   ```powershell
   flutter run
   ```

## Phase 2 Preview (Supabase Setup)
- Create a Supabase project at https://supabase.com
- Run `supabase/migrations/001_initial_schema.sql` in **SQL Editor**
- Copy `env.example.json` to `env.json` and fill in `SUPABASE_URL` and `SUPABASE_ANON_KEY` (never put `service_role` keys in the app!)
- `env.json` is gitignored.
