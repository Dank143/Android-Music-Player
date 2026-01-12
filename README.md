## Android Music Player

A local music player built with Kotlin and AndroidX. It scans device audio using MediaStore, plays audio in a foreground service with media-style notifications, supports queues (“Play Next”), favorites, playlists, theming, basic audio boosting via LoudnessEnhancer, sleep timer, search, and more.


### Key Features
- **Local library**: Scans device storage for audio using MediaStore (no network required)
- **Player controls**: Play/Pause, Next/Previous, Seek, Repeat, Headset button support (MediaSession)
- **Now Playing mini-player**: Persistent bottom sheet within the main UI
- **Foreground service + notification**: Media-style notification with actions and lockscreen info
- **Favourites**: Toggle per track; persisted via SharedPreferences (Gson)
- **Playlists**: Create/delete playlists, add/remove tracks; persisted via SharedPreferences (Gson)
- **Play Next queue**: Long-press a track to enqueue next; dedicated screen to manage
- **Search**: Filter library by title
- **Share**: Share the currently playing audio file
- **Sleep timer**: Stop after 15/30/60 minutes
- **Audio boost**: System `LoudnessEnhancer` with a vertical seek bar control
- **Equalizer integration**: Launches device equalizer UI if available
- **Theming**: Light and dark themes with accent variants


### Tech Stack
- Language: Kotlin (Kotlin Gradle plugin `1.6.10`)
- Android Gradle Plugin: `7.1.2`
- AndroidX / Material Components
- Glide (`4.13.2`) for artwork
- Gson (`2.8.9`) for persistence (SharedPreferences JSON)
- AndroidX Media (`1.6.0`) for media-style notifications / MediaSession
- VerticalSeekBar (`com.github.lukelorusso:VerticalSeekBar:1.2.7`) for booster UI


### App Configuration
- Application ID: `com.example.musicPlayer`
- Min SDK: `21`
- Target/Compile SDK: `33`
- Version: `1.4.3 (8)`
- ViewBinding: enabled


### Project Structure (high-level)
```
app/
  src/main/
    AndroidManifest.xml                 # Permissions, activities, service, receiver
    java/com/example/musicPlayer/
      ApplicationClass.kt               # Notification channel and constants
      MainActivity.kt                   # Library screen, nav drawer, search
      PlayerActivity.kt                 # Full player screen
      NowPlaying.kt                     # Mini-player fragment
      MusicService.kt                   # Foreground playback service + MediaSession
      NotificationReceiver.kt           # Handles notif actions (play/pause/next/prev/exit)
      Music.kt                          # Models (Music/Playlist), utils (format, art, colors, etc.)
      FavouriteActivity.kt              # Favourites grid
      PlaylistActivity.kt               # Playlists screen (create/delete)
      PlaylistDetails.kt                # View/edit tracks in a playlist
      PlayNext.kt                       # “Play Next” queue screen
      SettingsActivity.kt               # Theme + sorting
      SelectionActivity.kt              # Add-to-playlist selector w/ search
      adapters/
        MusicAdapter.kt                 # Library/playlist/selection list adapter
        FavouriteAdapter.kt             # Grid adapter for favourites and play-next
        PlaylistViewAdapter.kt          # Playlists grid adapter
    res/                                # Layouts, drawables, menus, themes, strings
build.gradle (project)                  # Kotlin/AGP versions, repositories (JitPack)
app/build.gradle                        # Module config, dependencies
```


### How It Works (Architecture Overview)
- **Data source**: `MainActivity.getAllAudio()` queries `MediaStore.Audio.Media` for local files, builds `Music` items, and filters nonexistent files.
- **Playback**:
  - `PlayerActivity` binds to `MusicService` and drives playback (`MediaPlayer` instance in the service).
  - `MusicService` manages a `MediaSessionCompat`, headset/media button events, and a media-style notification.
  - Notification actions are received by `NotificationReceiver`, which updates `PlayerActivity`/UI and service state.
- **Queues and lists**:
  - “Play Next” is a simple in-memory queue (`PlayNext.playNextList`), integrated into `PlayerActivity.musicListPA`.
  - Favourites and playlists are stored as JSON in SharedPreferences via Gson for persistence.
- **UI**:
  - `MainActivity` shows the library with search; `NowPlaying` fragment exposes a compact player.
  - `PlayerActivity` shows the full player, repeat, timer, equalizer, share, favourite toggle, and audio booster dialog.
  - `PlaylistActivity`, `PlaylistDetails`, and `SelectionActivity` provide playlist creation and management.
  - `FavouriteActivity` lists favourites; `PlayNext` displays and manages the upcoming queue.
- **Theming**: Multiple styles in `values/themes.xml`; `SettingsActivity` persists theme choice in SharedPreferences.


### Permissions
Declared in `AndroidManifest.xml`:
- `INTERNET` (unused for playback; safe to keep for future)
- `ACCESS_NETWORK_STATE` (unused for playback; safe to keep)
- `FOREGROUND_SERVICE` (required for playback service)
- `WRITE_EXTERNAL_STORAGE` (legacy storage access; requested at runtime in `MainActivity`)

Notes for modern Android:
- For Android 13+ (API 33), consider adding `READ_MEDIA_AUDIO` and removing legacy storage flags.
- For Android 10+ scoped storage changes, `requestLegacyExternalStorage="true"` is present but does not apply when `targetSdkVersion >= 30`. If you plan to target newer SDKs, migrate to the modern permissions (`READ_MEDIA_AUDIO`) and keep using MediaStore queries.


### Build and Run
1. Open the project in Android Studio (AGP 7.1.x compatible).
2. Allow Gradle Sync to complete (internet is required for dependencies like Glide and JitPack VerticalSeekBar).
3. Connect a device or start an emulator (API 21+). A physical device with local audio files is recommended.
4. Run the `app` configuration.
5. On first launch, grant storage-related permission when prompted (on modern Android, update the manifest to use `READ_MEDIA_AUDIO`).


### Usage Tips
- Long-press any track in the library list to open “More Features”:
  - Add to “Play Next” queue
  - View file details (name, duration, path)
- In the player:
  - Tap the heart to toggle favourite for the current track.
  - Use the equalizer button; if the device doesn’t support it, a toast explains.
  - Use the timer button to set 15/30/60-minute sleep timers.
  - Use the booster button to open the LoudnessEnhancer dialog and adjust gain.
- In playlists:
  - Use the “+” button to create a new playlist. Add songs via the selection screen.
  - Remove all tracks from a playlist using the “Remove All” action.


### Notable Classes
- `ApplicationClass`: Creates the notification channel and defines intent action constants.
- `MusicService`: Foreground service, `MediaPlayer` owner, MediaSession, and notification builder.
- `PlayerActivity`: Binds the service, handles playback UI, timers, equalizer, share, favourites, booster.
- `NotificationReceiver`: Handles notification actions (play/pause/next/prev/exit).
- `MainActivity`: Library listing, search, nav drawer, permissions, and persistence save on resume.
- `NowPlaying` (Fragment): Mini player controls and quick jump to the full player.
- `FavouriteActivity`, `PlaylistActivity`, `PlaylistDetails`, `SelectionActivity`, `PlayNext`: Feature-specific screens.
- `MusicAdapter`, `FavouriteAdapter`, `PlaylistViewAdapter`: RecyclerView adapters for lists and grids.
- `Music`, `Playlist`, `MusicPlaylist`: Models; see `Music.kt` for utilities (duration formatting, artwork extraction, color derivation, dialog theming, exit logic).


### Deep Links / File Intents
`PlayerActivity` declares an intent filter for `content://` URIs with `mimeType="audio/*"`. When another app sends an audio file via an `Intent.ACTION_VIEW`, the player can open and play it.


### Known Limitations / To Consider
- Storage permissions are implemented for legacy access (`WRITE_EXTERNAL_STORAGE`). For Android 13+, adopt `READ_MEDIA_AUDIO` for best compatibility.
- `FeedbackActivity` is referenced in the manifest but not present in the sources; either add it or remove its entry in `AndroidManifest.xml`.
- Equalizer availability depends on device OEM support.
- The “Audio Booster” uses `LoudnessEnhancer`; excessive gain can cause distortion—use carefully.
- Data persistence uses SharedPreferences and JSON; there’s no migration/versioning.


### Troubleshooting
- App doesn’t show any songs:
  - Ensure device actually has local audio files and permission is granted
  - For Android 13+, add `READ_MEDIA_AUDIO` and request it at runtime
- Notification controls not working:
  - Verify the app is running in the foreground service state and notification channel exists
  - Check OS background restrictions/battery optimizations
- Equalizer button does nothing:
  - Device may not provide `AudioEffect.ACTION_DISPLAY_AUDIO_EFFECT_CONTROL_PANEL`


### Dependencies (from `app/build.gradle`)
```gradle
implementation "org.jetbrains.kotlin:kotlin-stdlib:$kotlin_version"
implementation "androidx.core:core-ktx:1.7.0"
implementation "androidx.appcompat:appcompat:1.4.1"
implementation "com.google.android.material:material:1.5.0"
implementation "androidx.constraintlayout:constraintlayout:2.1.3"
implementation "androidx.legacy:legacy-support-v4:1.0.0"
implementation "com.github.bumptech.glide:glide:4.13.2"
annotationProcessor "com.github.bumptech.glide:compiler:4.13.2"
implementation "androidx.media:media:1.6.0"
implementation "com.google.code.gson:gson:2.8.9"
implementation "com.sun.mail:android-mail:1.6.2"
implementation "com.sun.mail:android-activation:1.6.2"
implementation "com.github.lukelorusso:VerticalSeekBar:1.2.7"
```


### Acknowledgements
- Glide by Bumptech
- AndroidX Media
- Material Components for Android
- Gson by Google
- VerticalSeekBar by Luke Lorusso


