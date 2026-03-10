# Tipper App Development Plan

## Overview
Build a nightclub tipping app using React Native (Expo) + Supabase

## Tech Stack
- **Frontend:** React Native (Expo)
- **Backend:** Supabase (PostgreSQL + PostGIS)
- **Testing:** Expo Go
- **Build:** EAS Cloud

## Auth Design
- Phone-based authentication (OTP via SMS)
- Signup: Phone + UserID/Handle + Password
- Supabase handles password hashing and security

## Database Schema (from specification)
Key tables:
- users (profiles, roles: customer/barista)
- anonymous_names (for public/follower names)
- pings (customer requests)
- subscriptions (premium tiers)
- follows (customer → barista relationships)
- messages (DMs)
- blocks

## Development Steps

### Step 1: Local Supabase
- [ ] Initialize local Supabase with CLI
- [ ] Create database schema from spec
- [ ] Test locally

### Step 2: Build App
- [ ] Set up Expo project (tipper)
- [ ] Connect to local Supabase
- [ ] Implement auth flow (phone OTP)
- [ ] Build UI screens per spec

### Step 3: Test
- [ ] Run `npx expo start`
- [ ] Scan QR with Expo Go
- [ ] Test all features locally

### Step 4: Production
- [ ] Create hosted Supabase project
- [ ] Migrate schema to production
- [ ] Switch app to production DB
- [ ] Build with EAS (`eas build`)
- [ ] Deploy to stores

## Credentials Needed
- Supabase account (for hosted)
- Expo account (for EAS builds)

## Files
- Project: ~/tipper/
- Specs: /media/sf_shared/tipping-app/docs/
- Local brain: ~/.local/bin/brain
