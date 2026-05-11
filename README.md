# Tunify

Tunify is a SoundCloud-inspired cross-platform music streaming app built with Flutter.  
It allows users to discover music, stream tracks, manage profiles, interact socially, send messages, and receive notifications.

The project was developed as part of a Software Engineering academic team project, with a focus on building a complete product using modern software engineering practices.

---

## Overview

Tunify aims to recreate the main experience of a social audio streaming platform.

The application includes:

- Music streaming and playback
- Track upload and management
- User profiles
- Social interactions
- Messaging
- Notifications
- Playlists
- Search and discovery
- Cross-platform support

The Flutter application supports:

- Android
- Windows Desktop

---

## Features

### Authentication

- User registration and login
- Token-based authentication
- Persistent user sessions
- Secure API request handling

### Profiles

- User profile pages
- Profile information display
- Profile images
- Suggested users
- Follow and unfollow functionality

### Track Upload

- Audio upload flow
- Track metadata management
- Artwork handling
- Public and private track visibility concept
- Upload processing states

### Playback

- Play and pause tracks
- Seek through audio
- Persistent mini-player
- Full player screen
- Queue handling
- Recently played tracks
- Listening history logic

### Social Interactions

- Like tracks
- Repost tracks
- Comment support
- Engagement counters

### Playlists

- Playlist screens
- Add and remove tracks
- Playlist details
- Playlist privacy concept

### Search and Discovery

- Home feed
- Search page
- Trending and discovery screens
- Track, user, and playlist discovery

### Messaging

- One-to-one direct messaging
- Conversation list
- Chat screen
- Message bubbles
- Track sharing inside chat
- Unread message count logic
- Real-time messaging structure

### Notifications

- Notification list screen
- Real-time notification handling
- Push notification support
- Unread notification counter
- Mark notifications as read

---

## Tech Stack

- Flutter
- Dart
- Riverpod
- Dio
- Firebase Cloud Messaging
- WebSockets / real-time communication
- REST API integration
- Clean Architecture
- Repository Pattern

---

## Architecture

The project follows a feature-based Clean Architecture structure.

```text
lib/
├── app/
├── core/
├── shared/
└── features/
    ├── auth/
    ├── profile/
    ├── social_graph/
    ├── upload/
    ├── player/
    ├── engagement/
    ├── playlists/
    ├── discovery/
    ├── messaging/
    ├── notifications/
    └── subscription/
