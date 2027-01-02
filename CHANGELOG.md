## Change Log

All notable changes to this project are listed here.  

Change are listed in reverse chronological order (newest to oldest).  

<span class="changelog">

###### [ 1.0.240 ] - 2027/01/02

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.316`. 

###### [ 1.0.239 ] - 2027/01/01

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.315`. 

###### [ 1.0.238 ] - 2026/12/31

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.313`. 
  * Merged Pull Request 272; Show the alias name as source.

###### [ 1.0.237 ] - 2026/12/29

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.312`. 
  * Corrected logic in `async_setup_entry` method's `_TokenUpdater` sub-method to prevent `KeyError` exceptions upon HA startup when the Spotify auth token is stale and tries to refresh.  The `_TokenUpdater` logic was being invoked before entry setup was complete.
  * Updated `async_setup` method to include the initialization of the shared data area (e.g. `hass.data.setdefault(DOMAIN, {})`).

###### [ 1.0.236 ] - 2026/12/29

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.311`. 
  * Added service `clear_spotify_object_cache` to clear internal memory cache of spotify catalog objects.

###### [ 1.0.235 ] - 2026/12/25

  * Updated config flow options to allow freeform text to be entered for the default device id configuration options.  This is in support of devices that frequently change their device id, so that a device name (non-changing value) can be specified.

###### [ 1.0.234 ] - 2026/12/24

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.310`. 

###### [ 1.0.233 ] - 2026/12/23

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.309`. 

###### [ 1.0.232 ] - 2026/12/21

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.308`. 

###### [ 1.0.231 ] - 2026/12/20

  * Added support for initially pairing a Spotify Soloist device.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.306`.  

###### [ 1.0.230 ] - 2026/12/17

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.305`.  
  * Updated underlying `SpotifyClient.GetPlayerPlaybackStateSonos` method to only call `GetTrack` method when the current playing uri has changed from the last played uri value.  This prevents an extra call to the Spotify Web API for track information.  Also did the same for `GetEpisode` when an episode is playing.  
  * ** IMPORTANT ** It may take some time for your quota to reset, so it may not fix the problem at first.  It still has to call GetTrack every 4 to 5 minutes (depending on song length) to the track info, and those calls will fail until your quota refills; you may even have to turn the player off overnight (oe even the next day) depending on your current quota value.

###### [ 1.0.229 ] - 2026/12/14

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.304`.  

###### [ 1.0.228 ] - 2026/12/12

  * Updated `__init__._TokenUpdater` exception logic to avoid generating HomeAssistantError exception when a token `invalid_grant` condition is detected.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.303`.  
  * Updated Python version from 3.13.5 to 3.14.11 due to HA 2026.10 release requirements.

###### [ 1.0.227 ] - 2026/12/11

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.301`.  
  * Added `SpotifyConnectStatePlayer` class to the underlying library that supports Spotify Connect devices via the Spotify internal "connect-state" API, which can be used for devices that the Spotify Web API marks as restricted (e.g. Sonos) so that playback is started as a real Spotify Connect session (visible and controllable from the Spotify apps).  It also removes the playing of content using the Sonos Local Queue.  Please refer to the [Spotify Desktop Player Authentication Configuration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-desktop-player-authentication-configuration) topic for how to configure it; Note that most Sonos and Google users have already performed this token setup.
  * Removed `sp_user_has_web_player_credentials` extra state attribute, as Spotify Web Player Credentials are no longer supported by Spotify.
  * Added `sp_user_has_desktop_player_auth_token` extra state attribute; Returns true if Spotify Desktop Player authorization token has been configured for the current UserProfile loginid; otherwise, False.
  * Updated underlying user profile to set the `Product` property to `"premium"` if the Spotify Web API does not return a value for the `product` attribute from the [Get Current Users Profile](https://developer.spotify.com/personal/documentation/web-api/reference/get-current-users-profile) response.
  * Updated underlying user profile to set the `Country` and `EMail` properties to `"unknown"` if the Spotify Web API does not return a value for these attributes from the [Get Current Users Profile](https://developer.spotify.com/personal/documentation/web-api/reference/get-current-users-profile) response.
  * Updated underlying `SpotifyClient` class to remove logic related to using the Spotify Web Player Cookie Credentials (e.g. old SP_DC / SP_KEY processing).  Spotify removed access to Spotify Web Player Credentials functionality as of 2025/05/12, so they have not been used in awhile (dead code).

###### [ 1.0.226 ] - 2026/12/01

  * Updated `browse_media` module to remove unsafe `pickle` library calls when serializing / deserializing Category objects.  JSON is now used instead of pickle.  Thanks to `Frenck`, `John Alexandersson` and `guccilive` for the identifying this security concern (and for the Pull Request).
  * Updated `list_application_credential_mappings` service to be registered as an administrator-only service - only HA Administrator accounts may execute this service.
  * Updated `get_cover_image_file`, `playlist_change`, `playlist_cover_image_add`, and `playlist_create` services to verify the image paths have the required access (via `allowlist_external_dirs` in `configuration.yaml`).  Thanks to `Frenck` and `John Alexandersson` for the identifying this security concern.
  * Updated `get_image_palette_colors` and `get_image_vibrant_colors` services to verify image sources have the required access (via `allowlist_external_dirs` in `configuration.yaml`) for file system paths.  Thanks to `John Alexandersson` for the identifying this security concern.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.299`.  

###### [ 1.0.225 ] - 2026/10/29

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.297`.  

###### [ 1.0.224 ] - 2026/10/08

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.296`.  

###### [ 1.0.223 ] - 2026/10/06

  * Updated `media_player.update` method to account for possible rate limit exceptions when calling the Spotify Web API.  The previous fix for this (1.0.218) did not account for all logic paths while trying to prevent repeated calls (every second) to the Spotify Web API when a Spotify rate-limit error occured.

###### [ 1.0.222 ] - 2026/10/01

  * Updated `manifest.json` to remove the following requirements due to new HASSFest validation errors (as of 2026/10/01): `urllib3`,`requests`,`zeroconf`,`pillow`.

###### [ 1.0.221 ] - 2026/09/16

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.295`.  

###### [ 1.0.220 ] - 2026/09/11

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.294`.  

###### [ 1.0.219 ] - 2026/09/10

  * Updated voice assist intent: `SpotifyPlusPlayerDeckControl`.  Added media player turn off / turn on voice support.  You will need to manually update your `custom_sentences\<language>` folder with these changes in order for the voice commands to be recognized.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.293`.  

###### [ 1.0.218 ] - 2026/09/01

  * Updated `media_player.update` method to account for possible rate limit exceptions when calling the Spotify Web API.  This was causing the scan interval to stay at zero and the next update interval to re-query immediately until the Spotify Web API was successful.

###### [ 1.0.217 ] - 2026/08/25

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.292`.  

###### [ 1.0.216 ] - 2026/08/23

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.291`.  
  * This updates Spotify Connect Zeroconf processing for devices that utilize the Spotify Connect token type of `accesstoken`.  These devices must now authenticate using an OAuth access token, and can no longer use Spotify Username / Password credentials.  You may need to complete the [Spotify Desktop Player Authentication Configuration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-desktop-player-authentication-configuration) setup in order to get your devices to support this.  Note that if you have Google Chromecast or Sonos devices, then you probably already have this set up and there should not be any impact.  This is due to the recent July 2026 Spotify developer changes to various authentication processes in their Spotify Web API backend.

###### [ 1.0.215 ] - 2026/08/21

  * Updated service `get_artists_albums` definition to change the `limit` argument max value from 50 to 10 due to Spotify 2026 July changes.  This also corrects a bug with Sonos devices that utilize `player_media_play_context` to play an artist context.
  * Updated service definitions to change the `limit` argument max value from 50 to 10 for the following services: `search_albums`, `search_artists`, `search_audiobooks`, `search_episodes`, `search_playlists`, `search_shows`, `search_tracks`.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.290`.  

###### [ 1.0.214 ] - 2026/08/10

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.288`.  

###### [ 1.0.213 ] - 2026/08/07

  * Added HA Media Browser UI search functionality.  The UI is limited, in that a limited number of search results can be displayed (no paging).
  * Updated service `get_users_top_tracks` to add the following arguments: `filter_artist`, `filter_album`, `filter_criteria`.
  * Updated service `get_users_top_artists` to add the following arguments: `filter_criteria`.
  * Updated service `get_album_new_releases` to add the following arguments: `filter_criteria`.
  * Updated service `get_artists_followed` to add the following arguments: `filter_criteria`.
  * Updated service `get_player_recent_tracks` to add the following arguments: `filter_criteria`.
  * Updated service `get_album_favorites` to add the following arguments: `filter_criteria`.
  * Updated service `get_audiobook_favorites` to add the following arguments: `filter_criteria`.
  * Updated service `get_episode_favorites` to add the following arguments: `filter_criteria`.
  * Updated service `get_playlist_favorites` to add the following arguments: `filter_criteria`.
  * Updated service `get_show_favorites` to add the following arguments: `filter_criteria`.
  * Updated service `get_track_favorites` to add the following arguments: `filter_criteria`.
  * Corrected various `services.yaml` entries (that contain integer arguments) to match service registration schema values in `__init.py__`.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.287`.  

###### [ 1.0.212 ] - 2026/07/28

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.284`.  

###### [ 1.0.211 ] - 2026/07/28

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.283`.  
  * This updates configuration data read / write to be thread safe.  This was causing issues in Home Assistant where multiple service definitions were defined that were overwriting configurations.  
  * Updated the following `spotifywebapipython.SpotifyClient` methods to remove the "deprecated" exception, as they can still be used by older authorization access tokens; note that new Spotify authorization access tokens (as of 2024/11/27 and later) will return a `deprecated` exception for these methods if the Spotify Web API returns a `404 - Not Found` status.  The methods restored were: `GetAlbumNewReleases`, `GetArtistRelatedArtists`, `GetArtistTopTracks`, `GetBrowseCategory`, `GetBrowseCategorys`, `GetCategoryPlaylists`, `GetFeaturedPlaylists`, `GetGenres`, `GetMarkets`, `GetPlaylistsForUser`, `GetTrackAudioFeatures`, `GetTracksAudioFeatures`, `GetTrackRecommendations`, `GetUsersPublicProfile`.  

###### [ 1.0.210 ] - 2026/07/27

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.282`.

###### [ 1.0.209 ] - 2026/07/26

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.281`.

###### [ 1.0.208 ] - 2026/07/25

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.279`.

###### [ 1.0.207 ] - 2026/07/21

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.277`.  Updated `MakeRequest` logic to check for `403 - Player command failed: Premium required` errors in the Spotify Web API response.  Spotify made some sort of change in their API that is not recognizing a valid access token that is passed!  The same request can be passed through after a slight delay successfully, which indicates it's a problem on the Spotify side.  This logic will retry the request a few times in a row, before giving up.

###### [ 1.0.206 ] - 2026/07/21

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.276`.  Updated `MakeRequest` logic to check for `401 - Access token missing` errors in the Spotify Web API response.  Spotify made some sort of change in their API that is not recognizing a valid access token that is passed!  The same request can be passed through after a slight delay successfully, which indicates it's a problem on the Spotify side.  This logic will retry the request a few times in a row, before giving up.
  * Updated `update` method to retrieve basic playlist details via the `GetPlaylist` call.  This was causing slow responses for playlists that contain a lot if items, when only basic playlist details are needed.
  * Updated `get_playlist` service to support the new `exclude_items` argument.

###### [ 1.0.205 ] - 2026/07/14

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.274`.

###### [ 1.0.204 ] - 2026/07/13

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.272`.  This updates configuration data read / write to be thread safe.  This was causing issues in Home Assistant where multiple service definitions were defined that were overwriting configurations.

###### [ 1.0.203 ] - 2026/07/04

  * Updated Voice Assist intent imports to delay loading until after initial startup.  This was causing `Detected blocking call to import_module with args ('custom_components.spotifyplus.intent')` exceptions starting with HA 2027.07.0 release.

###### [ 1.0.202 ] - 2026/06/20

  * Added support for new Spotify OAuth refresh token limitations.  The new logic will check for Spotify refresh token `invalid_grant errors`, as Spotify will deactivate refresh tokens after a 6 month period (starting 2026/07/20).  If found, it will place the integration into a "Reauthenticate" state, as well as create a new issue / persistent notification on how to re-authenticate the Spotify refresh token.  
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.271`.  

###### [ 1.0.201 ] - 2026/04/21

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.270`.  This adds logic to persist the player last played information to disk, so that playback can be restored from the given point.  This replaces the behavior of always defaulting to favorite tracks play.  Note that player last played information is tracked on a "per-user" basis (e.g. user A cannot resume play where user B left off).

###### [ 1.0.200 ] - 2026/03/16

  * Added newer brand icons in support of HA 2026.03.0 release that supports custom component branding.
  * Updated `_attr_media_position_updated_at` value to drop microseconds value; this avoids the progress "drift" when estimating the current progress position in front-end ui's.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.266`.  This updates the following methods to support [Spotify Web API 2026/02 Migration Changes](https://developer.spotify.com/documentation/web-api/tutorials/february-2026-migration-guide) functionality:  `GetPlaylist`, `GetPlaylistItems`.

###### [ 1.0.199 ] - 2026/03/02

  * Added support for Spotify Audiobook favorites to the media browser.  The heading in the media browser details will say "App" since HA does not have a media class built for audio books, so I had to utilize the "App" class for Audiobook functionality.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.264`.

###### [ 1.0.198 ] - 2026/02/28

  * Modify service `search_media` to support searching using `media_content_type` as well as `media_filter_classes` when searching media.

###### [ 1.0.197 ] - 2026/02/22

  * Added service `get_device_playback_state` to retrieve current playbck state for a specific device.
  * Reran with new release indicator due to github action errors.

###### [ 1.0.196 ] - 2026/02/22

  * Added service `get_device_playback_state` to retrieve current playbck state for a specific device.

###### [ 1.0.195 ] - 2026/02/21

  * Updated `config_flow` to verify that the PyOpenSSL module has not been injected into urllib3.  This was causing `certificate verify failed` errors to occur when trying to install the integration.  This can be caused by any custom component that injects the `pyopenssl` module into urllib3.

###### [ 1.0.194 ] - 2026/02/16

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.262`.
  * __Made numerous updates for the recent Spotify changes (2026/02/11) that removed functionality from their Spotify Web API.__
  * Added `SpotifyClient.CheckUserFavorites` method to check if one or more items are already saved in the current user's library. Accepts Spotify URIs for tracks, albums, episodes, shows, audiobooks, artists, users, and playlists.
  * Added `SpotifyClient.SaveUserFavorites` method to add one or more items to the current user's library. Accepts Spotify URIs for tracks, albums, episodes, shows, audiobooks, users, and playlists.
  * Added `SpotifyClient.RemoveUserFavorites` method to remove one or more items from the current user's library. Accepts Spotify URIs for tracks, albums, episodes, shows, audiobooks, users, and playlists.
  * Updated the following `SpotifyClient` methods to use the new `CheckUserFavorites` method: `CheckAlbumFavorites`, `CheckArtistsFollowing`, `CheckAudiobookFavorites`, `CheckEpisodeFavorites`, `CheckPlaylistFollowers`, `CheckShowFavorites`, `CheckTrackFavorites`, `CheckUsersFollowing`.
  * Updated the following `SpotifyClient` methods to use the new `SaveUserFavorites` method: `SaveAlbumFavorites`, `SaveAudiobookFavorites`, `SaveEpisodeFavorites`, `SaveShowFavorites`, `SaveTrackFavorites`, `FollowArtists`, `FollowPlaylist`, `FollowUsers`.
  * Updated the following `SpotifyClient` methods to use the new `RemoveUserFavorites` method: `RemoveAlbumFavorites`, `RemoveAudiobookFavorites`, `RemoveEpisodeFavorites`, `RemoveShowFavorites`, `RemoveTrackFavorites`, `UnfollowArtists`, `UnfollowPlaylist`, `UnfollowUsers`.
  * Updated the following `SpotifyClient` methods to return a "deprecated" exception, as they are no longer supported by Spotify: `GetAlbumNewReleases`, `GetAlbums`, `GetArtists`, `GetArtistTopTracks`, `GetAudiobooks`, `GetBrowseCategory`, `GetBrowseCategorys`, `GetChapters`, `GetEpisodes`, `GetMarkets`, `GetPlaylistsForUser`, `GetShows`, `GetTracks`, `GetUsersPublicProfile`.
  * Updated `SpotifyClient` search methods to limit parameter maximum / default values; maximum value has been reduced from 50 to 10, and the default value has been changed from 20 to 5.

###### [ 1.0.193 ] - 2026/02/13

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.260`.  
  * This update fixes problems activating Google Chromecast groups that contain legacy devices (Google Mini, etc).  Note that it may take up to 30 seconds when transferring playback to some Google Cast Group devices.

###### [ 1.0.192 ] - 2026/02/01

  * Updated strings.json (and translations) to remove http url references as examples.  This was causing HASSFest Validation errors in GitHub.

###### [ 1.0.191 ] - 2026/01/20

  * Updated service descriptions for the `entity_id` argument to more clearly define what the argument is for.

###### [ 1.0.190 ] - 2026/01/07

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.259`.  This changes encoding of Spotify Connect credentials to use UTF-8 encoding instead of ASCII encoding.  This was causing issues with authentication credetials that contain non-ascii characters.

###### [ 1.0.189 ] - 2026/01/04

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.258`.  This updates the `AuthTokenGenerator.py` sample code to account for changes to the Spotify Web API when using the Spotify Desktop Application client id.  As of around 2025/12/14, one can no longer retrieve user profile information when using the Spotify Desktop Application client id; trying to do so will result in a "429 - api rate limit exceeded" error message.

###### [ 1.0.188 ] - 2025/12/24

  * Updated `offset` max values from 500 to 10,000 in all services that support the `offset` argument.  Spotify limits the number of entries saved to 10,000 for most types, so it should be possible to use `offset: 10000, limit: 1` parameters to retrieve a specific value.

###### [ 1.0.187 ] - 2025/11/14

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.256`.

###### [ 1.0.186 ] - 2025/11/11

  * Updated `SpotifyPlusSearchPlayControl` intent handler `limit_total` values from 1 to 5 for all media search queries.  A value of 1 seems to cause Spotify to exclude playlist user favorite values.
  * Updated service `player_media_play_context` to add the `play_show_latest_episode` argument, which if True can be used to play the most current episode of a podcast show, starting at the beginning; otherwise, False to resume playing of the podcast episode that was previously played. Default is False. This argument is only considered for 'show' contexts.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.255`.

###### [ 1.0.185 ] - 2025/11/11

  * Updated German translation for new voice assist intent (thank you [brix29](https://github.com/brix29) for translating).

###### [ 1.0.184 ] - 2025/11/11

  * Added voice assist intent: `SpotifyPlusSearchPlayContent`.  This replaces 8 other intents (see below).
  * Removed 8 voice assist intents related to searching for and playing content: `SpotifyPlusPlayFavoriteTracks`, `SpotifyPlusSearchPlayArtistAlbum`, `SpotifyPlusSearchPlayArtistTrack`, `SpotifyPlusSearchPlayAudiobook`, `SpotifyPlusSearchPlayPlaylist`, `SpotifyPlusSearchPlayPodcast`, `SpotifyPlusSearchPlayPodcastEpisode`, `SpotifyPlusSearchPlayTrack`; manual removal from `config/custom_sentences` folder is required.
  * Added German translation for voice assist intents (thank you [brix29](https://github.com/brix29) for translating).
  * Added new message keys to the common template: `error_search_play_control_invalid`, `error_search_no_criteria`, `play_favorite_tracks`, `spotify_search_no_items_audiobook`.
  * Updated existing message keys in the common template: `spotify_search_no_items_album`, `spotify_search_no_items_playlist`, `spotify_search_no_items_podcast`, `spotify_search_no_items_podcast_episode`, `spotify_search_no_items_track`.
  * Added new lists to the common template: `spotifyplus_search_play_control_multi`, `spotifyplus_search_play_control_single`.

###### [ 1.0.183 ] - 2025/11/06

  * Added voice assist intent: `SpotifyPlusPlayerDeckControl`.  This replaces 5 other intents (see below).
  * Removed 5 voice assist intents related to player deck control: `SpotifyPlusPlayerMediaPause`, `SpotifyPlusPlayerMediaResume`, `SpotifyPlusPlayerMediaSkipNext`, `SpotifyPlusPlayerMediaSkipPrevious`, `SpotifyPlusPlayerMediaSkipStart`; manual removal from `config/custom_sentences` folder is required.
  * Added voice assist intent: `SpotifyPlusPlayerVolumeControl`.  This replaces 6 other intents (see below).
  * Removed 6 voice assist intents related to player volume control: `SpotifyPlusPlayerSetVolumeLevel`, `SpotifyPlusVolumeDown`, `SpotifyPlusVolumeMuteOff`, `SpotifyPlusVolumeMuteOn`, `SpotifyPlusVolumeUp`, `SpotifyPlusVolumeSetStep`; manual removal from `config/custom_sentences` folder is required.

###### [ 1.0.182 ] - 2025/11/05

  * Added voice assist intent: `SpotifyPlusFavoriteAddRemove`.  This replaces 14 other intents (see below).
  * Added voice assist intent: `SpotifyPlusGetNowPlayingInfo`.  This replaces 4 other intents (see below).
  * Removed 14 voice assist intents related to favorite processing: `SpotifyPlusFavoriteAlbumAdd`, `SpotifyPlusFavoriteAlbumRemove`, `SpotifyPlusFavoriteArtistAdd`, `SpotifyPlusFavoriteArtistRemove`, `SpotifyPlusFavoriteAudiobookAdd`, `SpotifyPlusFavoriteAudiobookRemove`, `SpotifyPlusFavoritePlaylistAdd`, `SpotifyPlusFavoritePlaylistRemove`, `SpotifyPlusFavoritePodcastAdd`, `SpotifyPlusFavoritePodcastRemove`, `SpotifyPlusFavoritePodcastEpisodeAdd`, `SpotifyPlusFavoritePodcastEpisodeRemove`, `SpotifyPlusFavoriteTrackAdd`, `SpotifyPlusFavoriteTrackRemove`; manual removal from `config/custom_sentences` folder is required.
  * Removed 4 voice assist intents related to nowplaying information processing: `SpotifyPlusNowPlayingInfoArtistBio`, `SpotifyPlusNowPlayingInfoAudiobook`, `SpotifyPlusNowPlayingInfoPodcast`, `SpotifyPlusNowPlayingInfoTrack`; manual removal from `config/custom_sentences` folder is required.

###### [ 1.0.181 ] - 2025/10/27

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.254`.

###### [ 1.0.180 ] - 2025/10/25

  * Added voice assist intents: `SpotifyPlusPlayerTransferPlayback`, `SpotifyPlusPlayFavoriteTracks`, `SpotifyPlusPlaylistCreate`, `SpotifyPlusSearchPlayArtistAlbum`, `SpotifyPlusSearchPlayArtistTrack`, `SpotifyPlusSearchPlayAudiobook`, `SpotifyPlusSearchPlayPodcast`, `SpotifyPlusSearchPlayPodcastEpisode`, `SpotifyPlusSearchPlayTrack`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Renamed voice assist intent `SpotifyPlusPlayPlaylist` to `SpotifyPlusSearchPlayPlaylist` to align with other "search and play" intents.
  * Added event listener to detect calls to the `conversation.reload` service, so that OUR intent cache is also cleared.

###### [ 1.0.179 ] - 2025/10/16

  * Added voice assist intents: `SpotifyPlusFavoriteAlbumAdd`, `SpotifyPlusFavoriteAlbumRemove`, `SpotifyPlusFavoriteAudiobookAdd`, `SpotifyPlusFavoriteAudiobookRemove`, `SpotifyPlusFavoritePlaylistAdd`, `SpotifyPlusFavoritePlaylistRemove`, `SpotifyPlusFavoritePodcastAdd`, `SpotifyPlusFavoritePodcastRemove`, `SpotifyPlusFavoritePodcastEpisodeAdd`, `SpotifyPlusFavoritePodcastEpisodeRemove`, `SpotifyPlusPlayPlaylist`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Moved all custom sentence definitions from the `custom_components/spotifyplus/samplecode/intents` to the `custom_components/spotifyplus/sentences` location, to keep it more aligned with HA built-in intents.
  * Moved all custom automation definitions from the `custom_components/spotifyplus/samplecode/automations` to the `custom_components/spotifyplus/automations` location.
  * Added `intent_loader` module to mimic loading custom_sentence data like the HA `conversation` module.  This allows access to intent response message templates from the IntentHandler class.  It also adds a "messages by platform" type, so that shared messages across the platform can be added to `responses -> MyPlatform -> my_message_key: "My message text"`.  Note that HA does not recognize this template data structure, so it can only be used by the `SpotifyplusIntentHandler` class.  See the `custom_components/spotifyplus/sentences/en/spotifyplus_common_en.yaml` file for examples.
  * Updated `media_player` extra state attribute `sp_context_uri` to include the parent show uri value for audiobook / podcast episodes.

###### [ 1.0.178 ] - 2025/10/15

  * Added voice assist intents: `SpotifyPlusFavoriteArtistAdd`, `SpotifyPlusFavoriteArtistRemove`, `SpotifyPlusFavoriteTrackAdd`, `SpotifyPlusFavoriteTrackRemove`, `SpotifyPlusGetInfoArtistBio`, `SpotifyPlusNowPlayingInfoArtistBio`, `SpotifyPlusNowPlayingInfoAudiobook`, `SpotifyPlusNowPlayingInfoPodcast`, `SpotifyPlusNowPlayingInfoTrack`, `SpotifyPlusPlayerSetVolumeLevel`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.252`.

###### [ 1.0.177 ] - 2025/10/13

  * Added voice assist intents: `SpotifyPlusVolumeMuteOff`, `SpotifyPlusVolumeMuteOn`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.251`.

###### [ 1.0.176 ] - 2025/10/12

  * Fixed service `get_image_palette_colors` argument `color_count` issue; accidentally changed it to `color_quality` in error.

###### [ 1.0.175 ] - 2025/10/12

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.250`.

###### [ 1.0.174 ] - 2025/10/12

  * Added voice assist intents: `SpotifyPlusVolumeDown`, `SpotifyPlusVolumeUp`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Removed requirement `colorlog>=6.9.0`; package is not used.

###### [ 1.0.173 ] - 2025/10/12

  * Added voice assist intents: `SpotifyPlusPlayerMediaPause`, `SpotifyPlusPlayerMediaResume`, `SpotifyPlusPlayerMediaSkipStart`, `SpotifyPlusPlayerSetRepeatMode`, `SpotifyPlusPlayerSetShuffleMode`, `SpotifyPlusVolumeSetStep`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Updated voice assist intents: `SpotifyPlusPlayerMediaSkipNext`, `SpotifyPlusPlayerMediaSkipPrevious` - removed the `device_name` slot, since it cannot transfer playback to devices that are not in the player device list (e.g. Google Cast, Sonos, etc).
  * Updated requirement `colorlog==6.7.0` to `colorlog>=6.9.0` to avoid conflicts with other custom integrations.
  * Updated requirement `ruff==0.1.3` to `ruff>=0.1.3` to avoid conflicts with other custom integrations.

###### [ 1.0.172 ] - 2025/10/10

  * Updated `config_flow` method `async_step_reauth_confirm` to load the account information correctly for the `reauth_confirm` dialog.  It seems the "id", "name", and "description" attributes are no longer stored in the core configuration entry `data` area.  For older entries, the attributes are still present; for newer entries they are not!  This was causing application credential reauth processing to fail, as it was using `data["id"]` syntax to get the Spotify account id (to display as part of the reauth dialog) and the attribute was not present.

###### [ 1.0.171 ] - 2025/10/09

  * Added voice assist intents: `SpotifyPlusPlayerMediaSkipNext`, `SpotifyPlusPlayerMediaSkipPrevious`.  Check out the [wiki docs](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Voice-Assist-Support#intent-index) for more information.
  * Updated `config_flow` logic to prevent the `No application_credentials platform for 'spotifyplus'` error dialog.  This was introduced with release v1.0.164, but only affects a limited number of users.

###### [ 1.0.170 ] - 2025/10/01

  * Updated sample code `voice_assist_spotifyplus.yaml`.

###### [ 1.0.169 ] - 2025/09/30

  * Added service `get_id_from_uri` to get the Id portion (e.g. `6vc9OTcyd3hyzabCmsdnwE`) of a Spotify URI value (e.g. `spotify:track:6vc9OTcyd3hyzabCmsdnwE`).
  * Updated service `volume_set_step` to add the `level_percent` argument, which can be used to express the step level as a percentage (1 to 100) instead of a float value.
  * Added state refresh call for all add / remove favorites services.
  * Added folder `automations` under the base `spotifyplus` folder that will house sample automations for HA Voice Assist commands for SpotifyPlus.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.249`.

###### [ 1.0.168 ] - 2025/09/27

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.248`.

###### [ 1.0.167 ] - 2025/09/26

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.247`.

###### [ 1.0.166 ] - 2025/09/26

  * Updated `player_media_play_track_favorites` service to add the `filter_artist` and `filter_album` arguments, which will filter track favorites by artist name, album name, or both.
  * Updated `get_track_favorites` service to add the `filter_artist` and `filter_album` arguments, which will filter track favorites by artist name, album name, or both.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.246`.

###### [ 1.0.165 ] - 2025/09/23

  * Added "already configured" check to config_flow to ensure user-specific configuration entry does not exist prior to saving the configuration.

###### [ 1.0.164 ] - 2025/09/23

  * Added some string resources for config_flow processing.
  * Removed auto-discovery of zeroconf configuration to avoid setup confusion.  Some users would experience the auto-discovery of the integration and others would not based upon current Spotify Connect resource definitions.

###### [ 1.0.163 ] - 2025/09/22

  * Added service `get_image_palette_colors` to get color palette RGB values from the specified image source, or the currently playing Spotify track / episode.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.245`.
  * re-published.

###### [ 1.0.162 ] - 2025/09/22

  * Added service `get_image_palette_colors` to get color palette RGB values from the specified image source, or the currently playing Spotify track / episode.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.245`.

###### [ 1.0.161 ] - 2025/09/13

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.242`.

###### [ 1.0.160 ] - 2025/09/08

  * Added configuration migration logic to update the config entry `unique_id` value to a truly unique id value (across all HA domains).  The previous versions were using the same `unique_id` value as the HA Spotify integration.  This was causing system log warnings to be generated when using both the HA Spotify integration and SpotifyPlus, which would turn into errors with the HA 2026.03 release.

###### [ 1.0.159 ] - 2025/09/02

  * Added service `list_application_credential_mappings`; List Home Assistant application credential mappings to determine which configuration entitys use which credential.  See [wiki documentation](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#list-application-credential-mappings) for more information.

###### [ 1.0.158 ] - 2025/08/31

  * Removed `"homeassistant": ">=2025.7.0",` from `manifest.json`; was causing github HASSFest Validation errors.

###### [ 1.0.157 ] - 2025/08/31

  * Removed `"homeassistant": ">=2025.7.0",` from `manifest.json`; was causing github HASSFest Validation errors.

###### [ 1.0.156 ] - 2025/08/30

  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.239`.

###### [ 1.0.155 ] - 2025/08/24

  * Added support for [`go-librespot`](https://github.com/devgianlu/go-librespot) Spotify Connect Zeroconf clients.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.238`.

###### [ 1.0.154 ] - 2025/08/18

  * Updated service `player_media_play_context` to fix `Malformed JSON` errors that would occur if the `positionMS` argument was used.
  * Updated service `player_transfer_playback` to utilize the new `PlayerLastPlayedInfo` class to resume play when there is no active device.  The track favorites will be used if there is no last played information set.
  * Added service `get_player_last_played_info` to get information about the content that was last playing on the Spotify Player, including context, item (track / episode), progress, and active device.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.237`.

###### [ 1.0.153 ] - 2025/08/10

  * Changed the `player_media_play_track_favorites` service to default the shuffle argument to `null`, which will match the `player_media_play_tracks` and `player_media_play_context` services.  Specify the following for the `shuffle` argument: True to set player shuffle mode to on; False to set player shuffle mode to off; null to leave the shuffle mode as-is. Default is null.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.236`.

###### [ 1.0.152 ] - 2025/08/06

  * Fixed a bug that was causing `AttributeError: 'Episode' object has no attribute 'UriOrigin'` errors when playing podcast episodes.

###### [ 1.0.151 ] - 2025/08/04

  * Added extra state attribute `sp_track_uri_origin` that denotes the currently playing track origin uri value resolved from playerstate `linked_from` data.  This value contains the origin track uri value if track re-linking is in effect; otherwise, it contains the same value as the `media_content_id` value.
  * Updated `spotifywebapipython` package requirement to `spotifywebapipython>=1.0.235`.

###### [ 1.0.150 ] - 2025/08/02

  * Updated the following services to support [Spotify Track Re-Linking](https://developer.spotify.com/documentation/web-api/concepts/track-relinking) functionality:  `get_album`, `get_albums`, `get_album_tracks`, `get_playlist_items`, `get_track`, `get_tracks`, `get_track_favorites`.  These services will now return the track re-linking properties (see below).
  * Added new properties for returned track data relating to track re-linking:
    * `id_origin` property that contains the origin Spotify ID for the track.  The `linked_from.id` value is returned if present; otherwise, the `id` value is returned.  This is a helper property, and is not part of the Spotify Web API specification.
    * `uri_origin` property that contains the origin Spotify URI for the track.  The `linked_from.Uri` value is returned if present; otherwise, the `Uri` value is returned.  This is a helper property, and is not part of the Spotify Web API specification.
    * `is_linked_from` property that determines whether or not the track is linked from another track (True) or not (False).  This is a helper property, and is not part of the Spotify Web API specification.
    * Added `linked_from` property that is part of the response when Track Relinking is applied, and the requested track has been replaced with a different track.  The track in the LinkedFrom object contains information about the originally requested track.
  * Updated package requirement from `spotifywebapipython>=1.0.233` to `spotifywebapipython>=1.0.234`.
 
###### [ 1.0.149 ] - 2025/08/02

  * Forgot to commit before publishing!  See next release.

###### [ 1.0.148 ] - 2025/07/30

  * Updated `search_media` service to return a SearchMedia object.
 
###### [ 1.0.147 ] - 2025/07/27

  * Added extra state attribute `sp_artist_uri` that denotes the currently playing artist uri.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.233.
  * Updated package requirement from `smartinspectpython>=3.0.37` to `smartinspectpython>=3.0.38`.

###### [ 1.0.146 ] - 2025/07/26

  * Added support for `search_media` service.  Search Spotify catalog information for albums, artists, playlists, tracks, shows, episodes or audiobooks that match a keyword string.  It is suggested that you utilize the various search custom services for searching Spotify catalog content, as they return much more detailed information.  The `search_media` service simply returns a list of HA `Broswmedia` objects of basic data (e.g. Title, Id, and Image URL).
  * Added service `search_all` to search Spotify catalog information about albums, artists, playlists, tracks, shows, episodes or audiobooks that match a keyword string. Audiobooks are only available within the US, UK, Canada, Ireland, New Zealand and Australia markets.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.231.
  * Updated Python version from 3.12.3 to 3.13.5 due to HA 2025.7 release requirements.

###### [ 1.0.145 ] - 2025/07/23

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.228.

###### [ 1.0.144 ] - 2025/07/22

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.227.

###### [ 1.0.143 ] - 2025/07/19

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.226.

###### [ 1.0.142 ] - 2025/07/18

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.225.

###### [ 1.0.141 ] - 2025/07/13

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.223.

###### [ 1.0.140 ] - 2025/07/12

  * Updated `player_media_play_context` service, increasing the `offset_position` argument max value from 500 to 11000 (max playlist items allowed by Spotify).

###### [ 1.0.139 ] - 2025/07/02

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.222.
  * Updated requirements: from `urllib3>=1.21.1,<1.27` to `urllib3>=2.0`.  Due to Home Assistant Core 2025.7.0 update requirements.

###### [ 1.0.138 ] - 2025/06/30

  * Re-published with a new version number due to wrong `spotifywebapipython` package requirement version (1.0.220 instead of 1.0.221).

###### [ 1.0.137 ] - 2025/06/28

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.221.

###### [ 1.0.136 ] - 2025/06/26

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.220.

###### [ 1.0.135 ] - 2025/06/24

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.218.

###### [ 1.0.134 ] - 2025/06/23

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.217.

###### [ 1.0.133 ] - 2025/06/21

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.216.

###### [ 1.0.132 ] - 2025/06/20

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.215.

###### [ 1.0.131 ] - 2025/06/19

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.214.

###### [ 1.0.130 ] - 2025/06/19

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.213.

###### [ 1.0.129 ] - 2025/06/19

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.213.

###### [ 1.0.128 ] - 2025/06/18

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.210.

###### [ 1.0.127 ] - 2025/06/17

  * Updated `player_media_play_context` service, adding the `shuffle` argument: True to enable player shuffle mode; False to disable player shuffle mode; None to use current player shuffle mode. Default is None.
  * Updated `player_media_play_tracks` service, adding the `shuffle` argument: True to enable player shuffle mode; False to disable player shuffle mode; None to use current player shuffle mode. Default is None.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.209.

###### [ 1.0.126 ] - 2025/06/14

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.208.

###### [ 1.0.125 ] - 2025/05/30

  * Updated the `__init__.py.options_update_listener` method to only acquire a token updater lock if reloading the configuration (due to UI options change).  Prior to the fix, the lock was being acquired if the token was refreshed OR if reloading the configuration (due to UI options change); this caused a thread deadlock to arise on the HA event-loop thread (configuration reload is performed on the event-loop thread), which caused the HA user-interface to hang / stop responding.

###### [ 1.0.124 ] - 2025/05/19

  * Updated logic in the `__init__._TokenUpdater` method to only refresh the Spotify authorization token once if required.  Prior logic would refresh the token numerous times if multiple HA worker threads detected an expired token.  This makes it less likely to cause a multi-thread deadlock that can lead to the HA user-interface freezing.
  * Removed unused `DataUpdateCoordinator` logic, as it is no longer used.

###### [ 1.0.123 ] - 2025/05/12

  * Restored ability to activate Google Chromecast devices from idle / sleep state.  Follow the steps in the [Spotify Desktop Player Authentication Configuration](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-desktop-player-authentication-configuration) guide to enable this functionality.
  * Removed Spotify Web Player credentials from integration configuration options.  These credentials were disabled by Spotify for use with the spotify Web API on 2025/05/07.
  * Removed extra state attribute `sp_user_has_web_player_credentials`.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.207.

###### [ 1.0.122 ] - 2025/05/08

  * Restored logic in the `__init__.py.options_update_listener` method to acquire a token updater lock if the token is being refreshed OR if integration configuration options were updated.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.206.

###### [ 1.0.121 ] - 2025/05/04

  * Updated the `__init__.py.options_update_listener` method to only acquire a token updater lock if the token is being refreshed.  Prior to the fix, the lock was being acquired if the token was refreshed OR if integration configuration options were updated.  This was causing a thread deadlock to arise if the Spotify token was refreshed while configuration options were being updated, which would hang the Home Assistant user-interface.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.204.
  * The above `spotifywebapiPython` package will now return an exception due to the functions being re-deprecated by the Spotify development team as of 2025/05/03.  More information can be found on the [Spotify Developer Forum Blog post](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) that was conveyed on November 27, 2024.  The following methods will now raise a `SpotifyApiError` exception due to the Spotify development team changes: `GetTrackRecommendations`, `GetGenres`.
  * Due to the above changes made by Spotify, any Algorithmic and Spotify-owned editorial playlists are no longer accessible by certain services (returns a `404 Not Found` error).  This means that any "Made For You" playlists cannot be returned in the `GetPlaylistFavorites` method results.  User-defined playlist favorites will be returned as normal.

###### [ 1.0.120 ] - 2025/04/29

  * Removed requirement that devices are required when configuring the integration, as some devices are not registered until AFTER configuration.

###### [ 1.0.119 ] - 2025/04/28

  * Added extra state attribute `sp_device_is_restricted` that denotes if the source device is considered a restricted device (true) or not (false) by the Spotify Web API.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.203.

###### [ 1.0.118 ] - 2025/04/27

  * Updated `media_player.select_source` service to pass the device id for the `deviceIdFrom` argument when calling the transfer playback service.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.202.

###### [ 1.0.117 ] - 2025/04/26

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.201.

###### [ 1.0.116 ] - 2025/04/25

  * Added configuration option [Auto Select Source on Turn ON](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#auto-select-source-on-turn-on) to automatically select the source device to transfer playback to (True) or not (False) when the media player is turned on (enabled by default).

###### [ 1.0.115 ] - 2025/04/24

  * Updated `media_player` initialization logic to use the default device id instead of the name if a DefaultDeviceId configuration option was specified.
  * Updated `media_player.turn_on` service logic to use the default device id instead of the name if a DefaultDeviceId configuration option was specified.

###### [ 1.0.114 ] - 2025/04/23

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.200.

###### [ 1.0.113 ] - 2025/04/12

  * Added service `trigger_scan_interval` to trigger a scan interval sequence, which will update HA State values from content currently being played on the user's Spotify account.  Use this service if you have external processes or automations that detect changes to the Spotify Player.  This service will then force the integration to immediately scan the Spotify Web API Player for updated player state.
  * Added configuration option [Auto Pause on Turn OFF](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#auto-pause-on-turn-off) to automatically pause the Spotify Player when the media player is turned off (enabled by default).
  * Added configuration option [Auto Resume on Turn ON](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#auto-resume-on-turn-on) to automatically resume the Spotify Player when the media player is turned on (enabled by default).

###### [ 1.0.112 ] - 2025/04/07

  * Updated service `get_image_vibrant_colors` to include the rgb, hsl, and population values along with the rgb_hex values.  
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.199.

###### [ 1.0.111 ] - 2025/04/06

  * Added service `get_image_vibrant_colors` to get vibrant color palette RGB values from the specified image source, or the currently playing Spotify track / episode.
  * Added service `get_track_audio_features` to get audio features for a single track based on the Spotify ID, or the currently playing track.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.198.

###### [ 1.0.110 ] - 2025/04/03

  * Changed transfer playback behavior to resume playback of the last playing track instead of defaulting to playing of track favorites if no active device was found and Spotify Web Player cookie credentials are in use.  Note that track favorites will be used if no active device was found and Spotify Web Player cookie credentials are NOT in use.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.195.

###### [ 1.0.109 ] - 2025/03/29

  * Added support for re-awakening Amazon devices from sleep mode.
  * Updated underlying `smartinspectpython` package requirement to version 3.0.37.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.194.

###### [ 1.0.108 ] - 2025/03/20

  * Fixed a bug that was causing state attribute `sp_play_time_remaining_est` to be calculated incorrectly.

###### [ 1.0.107 ] - 2025/03/19

  * Added extra state attribute: `sp_play_time_remaining_est` - Contains the number of seconds remaining to be played in the currently playing track or episode, or `null` if nothing is playing.  The value is only updated at every scan interval (e.g. 30 seconds) initially, but then reverts to updating every second for the final scan interval of the playing track.  This allows you to create automations that can reliably detect when the track is nearing (within 30 seconds of) end of play.

###### [ 1.0.106 ] - 2025/03/19

  * Added Time-based One Time Password processing. 
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.191.

###### [ 1.0.105 ] - 2025/03/17

  * Updated service `volume_set_step` to accept a range of 0.01 to 1.00 for the step level.

###### [ 1.0.104 ] - 2025/03/14

  * Updated underlying `spotifywebapipython` package requirement to version 1.0.190.

###### [ 1.0.103 ] - 2025/03/13

  * Corrected DefaultDeviceID behavior to select the configured device name when no active player was detected.
  * Added ability to hide devices from the source list by device id.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.189.

###### [ 1.0.102 ] - 2025/03/09

  * Added more device `cast_type` values to check for supported Chromecast devices: `null`; if `cast_type` is null, then assume it supports audio.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.188.

###### [ 1.0.101 ] - 2025/03/08

  * Fixed a bug in device name processing to properly display the Spotify Connect RemoteName value.  Prior code was causing the Zeroconf DeviceName to be displayed, which is sometimes not a user-friendly name.
  * Split the integration configuration options into 2 UI dialogs.
  * Added Spotify Web Player credentials to integration configuration options.  These credentials can now be specified in configuration options dialog, instead of the `spotifyplus_tokens.json` Token Cache File.  The configuration options take precedence if the credentials are found in both places.  If you have these options configured in the Token Cache File, it is suggested that you move them to the UI configuration, as the Token Cache File support will be removed in a future release.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.187.

###### [ 1.0.100 ] - 2025/03/07

  * Updated `smartinspectPython` package reference to `smartinspectpython` for PyPi.org requirements.
  * Updated `spotifywebapiPython` package reference to `spotifywebapipython` for PyPi.org requirements.
  * Updated underlying `smartinspectpython` package requirement to version 3.0.35.
  * Updated underlying `spotifywebapipython` package requirement to version 1.0.184.

###### [ 1.0.99 ] - 2025/02/26

  * Added service `volume_set_step` to set level used for volume step services.

###### [ 1.0.98 ] - 2025/02/26

  * Added support for Spotify FREE accounts that utilize elevated credentials to control the Spotify Player.  This requires that you complete the SpotifyPlus Integration [Spotify Web Player Authentication Setup](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-web-player-authentication-setup) instructions.  Check out the [Limitations topic](https://github.com/thlucas1/spotifyplus_card/wiki#limitations) for complete details with what to expect for Spotify FREE accounts.
  * Updated `SpotifyClient` methods to utilize the Spotify Web Player elevated access token (if configured) if a Spotify Player method is accessed.  This should prevent issues with Sonos devices.  This requires that you complete the SpotifyPlus Integration [Spotify Web Player Authentication Setup](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-web-player-authentication-setup) instructions; if not configured, then the Sonos Controller (e.g. SoCo) API is used to control the Sonos device.  The following methods were updated: `PlayerMediaPause`, `PlayerMediaResume`, `PlayerMediaSeek`, `PlayerMediaSkipNext`, `PlayerMediaSkipPrevious`, `PlayerSetRepeatMode`, `PlayerSetShuffleMode`, `PlayerSetVolume`, `PlayerTransferPlayback`, `AddPlayerQueueItems`.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.180.

###### [ 1.0.97 ] - 2025/02/22

  * Updated `SpotifyClient` methods to restore functions that were previously deprecated by the Spotify development team.  Note that the [Spotify Web Player Authentication Setup](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-web-player-authentication-setup) must be enabled to use these specific functions; if not enabled, the functions will raise a `deprecated` exception.  The following methods were restored: `GetArtistRelatedArtists`, `GetTrackRecommendations`, `GetTracksAudioFeatures`, `GetFeaturedPlaylists`, `GetCategoryPlaylists`, `GetGenres`, `GetPlaylist`,  `GetPlaylistFavorites`, `GetPlaylistItems`.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.174.

###### [ 1.0.96 ] - 2025/02/21

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.171.

###### [ 1.0.95 ] - 2025/02/20

  * Updated `SpotifyConnectDirectoryTask.GetSonosPlayer` method to optionally return the Sonos Group Coordinator when retrieving the Sonos Controller instance for a device.  This should prevent any `"play" can only be called/used on the coordinator in a group` errors.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.170.

###### [ 1.0.94 ] - 2025/02/18

  * Corrected a bug in the underlying `spotifywebapiPython` package that was causing a thread deadlock condition, which in turn caused the HA UI to lock up / freeze. 
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.168.
  * Added service `test_token_expire` to test token expiration logic.

###### [ 1.0.93 ] - 2025/02/17

  * Updated `SpotifyClient.PlayerMediaPlayContext` and `PlayerMediaPlayTracks` to utilize Spotify Web Player authorization token when starting play for Sonos and restricted devices.  This will cause play to start under Spotify Connect control, rather than using the Sonos Local Queue.  Refer to the [Spotify Web Player Authentication Setup](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-web-player-authentication-setup) wiki page for more information on how to configure it.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.165.

###### [ 1.0.92 ] - 2025/02/07

  * Updated `config_flow.async_oauth_create_entry` method to disable SpotifyClient Zeroconf directory browsing and properly dispose of resources when creating application credentials.

###### [ 1.0.91 ] - 2025/02/05

  * Properly dispose of SpotifyClient object when configuration updates are made and the integration is unloaded / reloaded.  Zeroconf Directory Task events were still registered after updating the configuration, which would cause the DeviceAdd / DeviceUpdate / DeviceRemove events to fire multiple times for the same service update event.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.164.

###### [ 1.0.90 ] - 2025/02/01

  * Fixed `turn_on` logic to transfer playback to the correct source on initial startup.
  * Removed `DataUpdateCoordinator` logic, as it is no longer required since the Spotify Connect device list is updated in real-time via Zeroconf notifications.
  * Changed all references of `HomeAssistantError` to `IntegrationError` to more accurately reflect logging errors.
  * Updated service descriptions and translation strings to indicate DEPRECATED parameters (e.g. parameters no longer used).
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.163.

###### [ 1.0.89 ] - 2025/01/28

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.162.

###### [ 1.0.88 ] - 2025/01/27

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.161.

###### [ 1.0.87 ] - 2025/01/26

  * Updated the `__init__._OnDataUpdateCoordinatorInterval` method to correct a possible thread deadlock when the Spotify authorization token expired.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.159.

###### [ 1.0.86 ] - 2025/01/22

  * Added support for Google Chromecast devices.
  * Moved support for Sonos devices to the underlying `spotifywebapiPython` package.
  * Removed service `player_activate_devices`.  This method is no longer needed, as devices are automatically resolved / activated now.
  * Removed `soco` package requirement.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.156.
  * Updated underlying `smartinspectPython` package requirement to version 3.0.34.

###### [ 1.0.85 ] - 2025/01/09

  * Added [configuration option](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#always-on) to specify the player state is to remain turned on at all times (True) or if TURN_ON / TURN_OFF features are enabled (False, default).
  * Added "auto-power on" processing to various services that can start / resume playing media: `player_media_play_context`, `player_media_play_track_favorites`, `player_media_play_tracks`, `player_media_resume`, and `media_play` (e.g. start / resume playback).  This feature was already available for the `play_media` service, but only if a supported media_type was specified and no enqueueing).

###### [ 1.0.84 ] - 2025/01/07

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.139.  Updated `SpotifyDiscovery._OnServiceStateChange` method to correctly update the Zeroconf DiscoveryResults instance.  The serviceinfo `Key` value must be used to update the device entry (not its `Id` value).

###### [ 1.0.83 ] - 2025/01/06

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.138.

###### [ 1.0.82 ] - 2025/01/05

  * Corrected state being set to idle for Sonos devices, which was introduced with v1.0.76 release.  For Sonos devices, the Spotify Web API reports an empty playstate since the SoCo API is actually controlling player.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.137.

###### [ 1.0.81 ] - 2025/01/05

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.135.

###### [ 1.0.80 ] - 2025/01/04

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.134.  Updated `SpotifyClient` methods `PlayerActivateDevices` and `GetSpotifyConnectDevice` to re-create the ZeroconfConnect connection instance if the device IP address or port changed after Zeroconf rediscovery on a Disconnect call sequence.

###### [ 1.0.79 ] - 2025/01/03

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.133.  Modified `SpotifyDiscovery._OnServiceStateChange` method to process Zeroconf Update and Remove notifications.

###### [ 1.0.78 ] - 2025/01/02

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.132.  Updated `SpotifyClient` methods `PlayerActivateDevices` and `GetSpotifyConnectDevice` to rediscover the Spotify Connect Zeroconf device after a Disconnect call is issued.  It has been found that some device manufacturers (e.g. Denon) stop and restart the Zeroconf server on the device after a `resetUsers` (e.g. disconnect) call is made, which changes the IP Port number that the device listens on for incoming connections.
  * Removed the deprecated service `player_resolve_device_id` (since 2024/08/15); use the `get_spotify_connect_device` service instead.

###### [ 1.0.77 ] - 2025/01/01

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.131.  Modified `ZeroconfConnect.GetInformation` method logic to automatically retry the connection (after 250ms, 10s max) to the Spotify Connect Zeroconf device service if a "connection refused" was returned while trying to get device information.  Some Spotify Connect devices take a little bit longer to start accepting connections again after a change.

###### [ 1.0.76 ] - 2024/12/28

  * Updated logic to correctly account for idle state; the integration will go into idle state (instead of staying in paused state) after it detects that the Spotify Web API has dropped the current play state (e.g. the device disconnects from Spotify Connect).
  * Added extra state attribute: `sp_source_list_hide` - List of device names (in lower-case) to hide from the source list.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.130.  

###### [ 1.0.75 ] - 2024/12/21

  * Added service `get_cover_image_file` to get the contents of an image url and transfer the contents to the local file system.  This service should only be used to download images for playlists that contain public domain images.  It should not be used to download copyright protected images, as that would violate the Spotify Web API Terms of Service.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.129.  

###### [ 1.0.74 ] - 2024/12/20

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.128.  

###### [ 1.0.73 ] - 2024/12/20

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.127.  

###### [ 1.0.72 ] - 2024/12/18

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.126.  

###### [ 1.0.71 ] - 2024/12/17

  * Added extra state attribute: `sp_playing_type` - object type of the currently playing item, or null if nothing is playing.  If not null, it can be one of `track`, `episode`, `ad` or `unknown`.  This allows you to detect when an advertisement is playing for Spotify Free accounts.
  * Bypassed logic in `turn_on` service for Spotify Free account to transfer playback and resume play.  These were failing for Spotify Free accounts, since they require Premium account to execute.
  * Removed unsupported features for Spotify Free subscription: PAUSE, PLAY, PLAY_MEDIA, SELECT_SOURCE, VOLUME_MUTE, VOLUME_SET, VOLUME_STEP.  These features require Spotify premium membership.
  * Replaced caught exception calls of `raise HomeAssistantError` with `raise ServiceValidationError`, which should reduce stack traces in the logs which are not necessary.
  
###### [ 1.0.70 ] - 2024/12/12

  * Added [configuration option](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#spotify-polling-scan-interval) to specify the Spotify polling scan interval.  This option specifies the polling scan interval (in seconds) used to query Spotify Player playstate.

###### [ 1.0.69 ] - 2024/12/09

  * Updated code when calling the spotifywebapiPython `GetPlaylist` method to not log exception information if the call fails.  This was causing exceptions to be logged when trying to retrieve details for Spotify-owned algorithmic playlist details; the call now fails due to the unannounced Spotify Web API changes that were made by the Spotify Developer Team on 2024/11/27.  Note that the call works fine for user-defined playlists.
  * The `media_playlist` extended attribute will now display `Unknown` if the currently playing context is a Spotify-owned algorithmic playlist (e.g. "Daily Mix 1", etc). It will display the correct playlist name if the currently playing context is a user-defined playlist.  
  * The `sp_playlist_name` extended attribute will now display `Unknown` if the currently playing context is a Spotify-owned algorithmic playlist (e.g. "Daily Mix 1", etc).  It will display the correct playlist name if the currently playing context is a user-defined playlist.  
  * Updated service `turn_on` to first check if the previously selected source is active or not; if so, then play is resumed immediately; if not, then a `source_select` is performed to activate the selected source.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.125.  

###### [ 1.0.68 ] - 2024/12/06

  * Updated service `player_transfer_playback` to resume play if `play=True` and `force_activate_device=True`.  If forcefully activating a device, then we need to resume play manually if `play=True` was specified; this is due to the device losing its current status since it was being forcefully activated (e.g. disconnected and reconnected).
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.123.

###### [ 1.0.67 ] - 2024/12/02

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.122.
  * The above `spotifywebapiPython` package will now return an exception due to the functions being deprecated by the Spotify development team.  More information can be found on the [Spotify Developer Forum Blog post](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) that was conveyed on November 27, 2024.  The following methods will now raise a `SpotifyApiError` exception due to the Spotify development team changes: `GetArtistRelatedArtists`, `GetTrackRecommendations`, `GetTrackAudioFeatures`, `GetFeaturedPlaylists`, `GetCategoryPlaylists`, `GetGenres`.  The following properties were also marked as deprecated for the same reason: `TrackSimplified.PreviewUrl`.
  * Due to the above changes made by Spotify, any Algorithmic and Spotify-owned editorial playlists are no longer accessible or have more limited functionality.  This means that you can no longer obtain details via the `SpotifyClient.GetPlaylist` and `SpotifyClient.GetPlaylistItems` methods for Spotify-owned / generated content (e.g. "Made For You", etc).  A `404 - Not Found` error will be returned when trying to retrieve information for these playlist types.

###### [ 1.0.66 ] - 2024/11/20

  * Added service `get_playlist_cover_image` to get the current image associated with a specific playlist.
  * Added service `get_playlists_for_user` to get a list of the playlists owned or followed by a Spotify user.
  * Added service `player_media_pause` to pause media play for the specified Spotify Connect device.
  * Added service `player_media_resume` to resume media play for the specified Spotify Connect device.
  * Added service `player_media_skip_next` to skip to next track in the user's queue for the specified Spotify Connect device.
  * Added service `player_media_skip_previous` to skip to previous track in the user's queue for the specified Spotify Connect device.
  * Updated service `playlist_items_add` to return a result property that contains a snapshot ID for the updated playlist.
  * Updated service `playlist_items_clear` to return a result property that contains a snapshot ID for the updated playlist.
  * Updated service `playlist_items_remove` to return a result property that contains a snapshot ID for the updated playlist.
  * Added service `playlist_items_reorder` to reorder items in a user's playlist.
  * Added service `playlist_items_replace` to replace one or more items in a user's playlist. Replacing items in a playlist will overwrite its existing items. This service can also be used to clear a playlist.
  * Added service `check_users_following` to check to see if the current user is following one or more users.
  * Updated service `zeroconf_device_connect` to add the `delay` argument.
  * Updated service `zeroconf_device_disconnect` to add the `delay` argument.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.121.

###### [ 1.0.65 ] - 2024/11/15

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.119.

###### [ 1.0.64 ] - 2024/11/03

  * Added service `add_player_queue_items` to add one or more items to the end of the user's current Spotify Player playback queue. 
  * Added service `get_artist_related_artists` to get Spotify catalog information about artists similar to a given artist.  Similarity is based on analysis of the Spotify community's listening history.
  * Added service `get_artist_top_tracks` to get Spotify catalog information about an artist's top tracks by country.
  * Added service `get_audiobook` to get Spotify catalog information for a single audiobook.  Audiobooks are only available within the US, UK, Canada, Ireland, New Zealand and Australia markets.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.114.

###### [ 1.0.63 ] - 2024/10/31

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.113.

###### [ 1.0.62 ] - 2024/10/27

  * Added service `get_track_recommendations` to get track recommendations for specified criteria.
  * Added the following extra state attribute: `sp_track_is_explicit` - denotes the nowplaying track contains explicit lyrics (true) or not (false).

###### [ 1.0.61 ] - 2024/10/22

  * Added service `get_audiobook_chapters` to get Spotify catalog information about an audiobook's chapters.
  * Added service `get_chapter` to get Spotify catalog information about a single audiobook chapter.
  * Added service `check_playlist_followers` to check to see if the current user is following a specified playlist.
  * Added service `get_album_tracks` to get Spotify catalog information about an album's tracks.  
  * Added service `get_artist_info` to get artist about information from the Spotify Artist Biography page for the specified Spotify artist ID.
  * Added service `get_playlist_items` to get full details of the items of a playlist owned by a Spotify user.
  * Updated service `get_spotify_connect_devices` to return a `SpotifyConnectDevices` instead of a list of `Device` instances.  This contains more detailed information about the device, as well as when the list was last refreshed from real-time queries.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.112.

###### [ 1.0.60 ] - 2024/10/04

  * Added service `player_media_seek` to seek to the given absolute or relative position in the user's currently playing track for the specified Spotify Connect device.
  * Updated service `get_show_favorites` to include the `exclude_audiobooks` argument, which allows you to limit the results to only podcast items (by default).  For some reason, the Spotify Web API returns both audiobook and podcast items.
  * Updated Spotify Connect device processing to only require the userid and password configuration options when authenticating to devices that require user and password values.  Some devices only require a loginid value (e.g. spotifyd, Spotify Connect AddOn, librespot, Sonos, etc).  The user should not have to specify userid and password options if they are not required!
  * Updated service description strings to correct HASSFest validation errors on GitHub.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.106.

###### [ 1.0.59 ] - 2024/09/28

  * Added support for devices that utilize spotifyd / librespot.  See the [wiki documentation](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#librespot-and-spotifyd-device-support) for more information on how to configure support for spotifyD / librespot applications.
  * Corrected the `media_content_id` attribute value when content is played on a Sonos device.  Prior to this fix, the value was loaded from the Sonos Soco API `get_current_track_info.uri` value that contained the `x-sonos-vli` value (e.g. `x-sonos-vli:RINCON_38420B909DC801400:2,spotify:e934941535d7b182815bf688490ce8a8`).  The `media_content_id` attribute value now contains a true Spotify URI value (e.g. `spotify:track:6kYyS9g4WJeRzTYqsmcMmM`).
  * Added the following extra state attribute: `sp_device_is_brand_sonos` - denotes the source device is a Sonos brand device (true) or not (false).
  * Added service `get_track` to get Spotify catalog information for a single track identified by its unique Spotify ID.
  * Added service `get_episode` to get Spotify catalog information for a single episode identified by its unique Spotify ID.
  * Added `SoCo` requirements.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.101.

###### [ 1.0.58 ] - 2024/09/25

  * Added the following extra state attribute: `sp_item_type` - denotes the type of episode being played: `podcast` or `audiobook`.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.99.

###### [ 1.0.57 ] - 2024/09/20

  * Added service `get_audiobook_favorites` to get a list of the audiobooks saved in the current Spotify user's 'Your Library'.
  * Added service `get_episode_favorites` to get a list of the episodes saved in the current Spotify user's 'Your Library'.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.97.

###### [ 1.0.56 ] - 2024/09/19

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.96.

###### [ 1.0.55 ] - 2024/09/16

  * Added service `check_album_favorites` to check if one or more albums (or the currently playing album) exists in the current user's 'Your Library' favorites.
  * Added service `check_artists_following` to check if one or more artists (or the currently playing artist) exists in the current user's 'Your Library' favorites.
  * Added service `check_audiobook_favorites` to check if one or more audiobooks (or the currently playing audiobook) exists in the current user's 'Your Library' favorites.
  * Added service `check_episode_favorites` to check if one or more episodes (or the currently playing episode) exists in the current user's 'Your Library' favorites.
  * Added service `check_show_favorites` to check if one or more shows (or the currently playing show) exists in the current user's 'Your Library' favorites.
  * Added service `check_track_favorites` to check if one or more tracks (or the currently playing track) exists in the current user's 'Your Library' favorites.
  * Added service `get_tracks_audio_features` to get audio features for multiple tracks based on their Spotify IDs.
  * Updated service `follow_playlist` to make the `playlistId` argument optional; if not supplied, the currently playing playlist id value is used instead.
  * Updated service `get_album` to make the `albumId` argument optional; if not supplied, the currently playing album id value is used instead.
  * Updated service `get_artist` to make the `artistId` argument optional; if not supplied, the currently playing artist id value is used instead.
  * Updated service `get_artist_albums` to make the `artistId` argument optional; if not supplied, the currently playing artist id value is used instead.
  * Updated service `get_playlist` to make the `playlistId` argument optional; if not supplied, the currently playing playlist id value is used instead.
  * Updated service `get_show` to make the `showId` argument optional; if not supplied, the currently playing show id value is used instead.
  * Updated service `get_show_episodes` to make the `showId` argument optional; if not supplied, the currently playing show id value is used instead.
  * Updated service `unfollow_playlist` to make the `playlistId` argument optional; if not supplied, the currently playing playlist id value is used instead.
  * Added the following extra state attributes: `sp_playlist_name`, `sp_playlist_uri`, `sp_user_country`, `sp_user_display-name`, `sp_user_email`, `sp_user_id`, `sp_user_product`, `sp_user_uri`.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.95.

###### [ 1.0.54 ] - 2024/08/22

  * Updated `config_flow` to correct a bug in the token authorization process that was introduced in v1.0.52 with the Token Cache file location change.  This was preventing new instances of the integration to be setup due to `connection_error` exceptions in the Spotify OAuth2 authorization method.
  * Updated `media_player.select_source` service to correctly process the state of the player so that the player resume playing on the target source.  Prior to this fix, play was not resumed (e.g. still paused) on the target source.

###### [ 1.0.53 ] - 2024/08/20

  * Added `DefaultDeviceId` processing to set the default device id (or name) to use for player transport methods (e.g. play, pause, skip, etc) that do not specify a device id and there is no active Spotify player detected.  This should avoid the `No Active Device` exceptions returned from the Spotify Web API when playback transport methods are called after long pauses of inactivity.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.88.

###### [ 1.0.52 ] - 2024/08/19

  * Changed storage location of authorization Token Cache file to prevent data loss on version updates.  The file was moved from `\config\custom_components\spotifyplus\data\tokens.json` to `\config\.storage\spotifyplus_tokens.json`, which will allow it to persist between version updates.  Note that you can simply copy the Token Cache file from the old location to the new location prior to this update, so that you don't have to re-run the AuthTokenGenerator.py script again.
  * Added service `remove_audiobook_favorites` to remove one or more audiobooks (or the currently playing audiobook) from the current user's 'Your Library' favorites.
  * Added service `remove_episode_favorites` to remove one or more show episodes (or the currently playing episode) from the current user's 'Your Library' favorites.
  * Added service `remove_show_favorites` to remove one or more shows (or the currently playing show) from the current user's 'Your Library' favorites.
  * Added service `save_audiobook_favorites` to save one or more audiobooks (or the currently playing audiobook) to the current user's 'Your Library' favorites.
  * Added service `save_episode_favorites` to save one or more show episodes (or the currently playing episode) to the current user's 'Your Library' favorites.
  * Added service `save_show_favorites` to save one or more shows (or the currently playing show) to the current user's 'Your Library' favorites.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.86.

###### [ 1.0.51 ] - 2024/08/18

  * Updated service `player_transfer_playback` to check Sonos transport status after transferring playback to the target device, and play / pause the transport as designated by the `play` argument.

###### [ 1.0.50 ] - 2024/08/18

  * Updated service `select_source` to refresh the Spotify Connect device list prior to selecting the new source.
  * Updated service `player_transfer_playback` to refresh the Spotify Connect device list prior to transferring playback to the target device.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.84.

###### [ 1.0.49 ] - 2024/08/16

  * Updated service `zeroconf_device_connect` to correctly process Spotify Connect requests for token type `authorization_code` devices.  This requires you to setup a seperate OAuth2 authorization access token outside of Home Assistant in order to activate these devices.  This (currently) only affects Sonos devices, as they are the only manufacturer (that I am aware of) that implements the `authorization_code` token type.  More information can be found in the [wiki documentation](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Device-Configuration-Options#oauth2-token-for-tokentypeauthorization_code-devices).
  * Added service `get_spotify_connect_device` to get information about a specific Spotify Connect player device, and (optionally) activate the device if it requires it.
  * Updated service `player_resolve_device_id` with deprecated status, as the `get_spotify_connect_device` service offers the same (and more) functionality.
  * Updated service descriptions for services that specify a `limit` argument.
  * Added `sortResult` argument to the various services that return lists that can be sorted.  If True (default), result items are sorted by name prior to returning to the caller; otherwise, results are left in the order that the Spotify Web API returned them.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.83.

###### [ 1.0.48 ] - 2024/08/10

  * Updated service `player_media_play_track_favorites` to transfer the Spotify users track favorites (200 max) to the Sonos device and play them from a local queue.  See the [Sonos Limitations](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Spotify-Connect-Brand-Notes#sonos) wiki documentation for further details about Sonos-related issues.

###### [ 1.0.47 ] - 2024/08/05

  * Added configuration option to hide specified device names from the HA media player UI source list.

###### [ 1.0.46 ] - 2024/08/04

  * Updated service `player_transfer_playback` to transfer the Spotify users queue (20 items max) to the Sonos device (instead of just the currently playing track).  See the [Sonos Limitations](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Spotify-Connect-Brand-Notes#sonos) wiki documentation for further details about Sonos-related issues.

###### [ 1.0.45 ] - 2024/07/30

  * Updated service `player_transfer_playback` to support Sonos devices with some limitations; see the [Sonos Limitations](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Spotify-Connect-Brand-Notes#sonos) wiki documentation for further details.
  * Updated service `player_media_play_context` and `player_media_play_tracks` to support Sonos devices with some limitations; see the [Sonos Limitations](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Spotify-Connect-Brand-Notes#sonos) wiki documentation for further details.
  * Fixed a bug in the `player_transfer_playback` service that was not transferring control to offline Spotify Connect devices.

###### [ 1.0.44 ] - 2024/07/24

  * Updated service `player_set_shuffle_mode` to correctly set shuffle mode for Sonos devices.
  * Updated service `player_set_repeat_mode` to correctly set repeat mode for Sonos devices.
  * Updated service `player_set_volume_level` to correctly set volume level for Sonos devices.

###### [ 1.0.43 ] - 2024/07/23

  * Updated service `player_media_play_context` to correctly default the `position_ms` and `offset_position` argument values.  This was causing the playlist to always start at the first track if the `offset_position` argument value was not supplied.  This manifested itself when shuffle was enabled, as the playlist should have started at a random track and was not doing so.
  * Updated service `player_media_play_tracks` to correctly default the `position_ms` argument value.

###### [ 1.0.42 ] - 2024/07/23

  * Added service `player_set_repeat_mode` that sets repeat mode for the specified Spotify Connect device.
  * Added service `player_set_shuffle_mode` that sets shuffle mode for the specified Spotify Connect device.
  * Added service `player_set_volume_level` that sets volume level for the specified Spotify Connect device.

###### [ 1.0.41 ] - 2024/07/18

  * Added support for Sonos device control and status updates via the Python [SoCo (Sonos Controller) API](https://docs.python-soco.com/en/latest/) package.  These changes will allow you to control playback, obtain current status, and transfer Spotify Connect Player control to / from the device.  Note that this works best when the device is controlled by the various Spotify Applications (e.g. Desktop, Mobile, and Web).  Sonos devices that are controlled by the Sonos Applications can behave erratically when controlled by SpotifyPlus.  More information on why that is can be found on the [Spotify Connect Brand Notes](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Spotify-Connect-Brand-Notes) wiki documentation page.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.76.

###### [ 1.0.40 ] - 2024/07/02

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.73.
  * Updated `SpotifyClient.GetSpotifyConnectDevices` to gracefully handle device unavailable scenarios.  It will try to reach the device by its direct HostIpAddress first; if that fails, then it will try to reach the device by its Server alias; if that fails, then it will log a warning that the device could not be reached and press on.
  * Updated `ZeroconfConnect.Disconnect` to check for an invalid JSON response. It has been found that some devices (Sonos, etc) do not return a proper JSON response for the `resetUsers` action.  If a JSON response was not returned, then it will treat the http status code as the response code; if it's not a 200, then it will raise an exception.

###### [ 1.0.39 ] - 2024/06/28

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.72.

###### [ 1.0.38 ] - 2024/06/27

  * Corrected various services that use float values that were incorrectly defined as strings by the service schema.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.71.

###### [ 1.0.37 ] - 2024/06/27

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.70.

###### [ 1.0.36 ] - 2024/06/26

  * Added support for Spotify Connect LoginID specification in configuration options.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.69.

###### [ 1.0.35 ] - 2024/06/26

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.68.

###### [ 1.0.34 ] - 2024/06/25

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.67.

###### [ 1.0.33 ] - 2024/06/25

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.66.
  * The underlying `spotifywebapiPython` update changes the way the Spotify Connect Zeroconf API processes the `status` and `spotifyError` response values.  Some Spotify Connect devices return them as strings, while other return them as numerics.  Spotify Zeroconf API specifically says they should be returned as integer values.

###### [ 1.0.32 ] - 2024/06/25

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.65.
  * The underlying `spotifywebapiPython` update changes the way the Spotify Connect Zeroconf API `addUser` call is processed to account for "ERROR-INVALID-PUBLICKEY" statuses returned for some devices.  This will retry the connection request with the PublicKey value returned from the initial request.

###### [ 1.0.31 ] - 2024/06/24

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.64.
  * The underlying `spotifywebapiPython` update changes the way Spotify Connect Zeroconf API return codes are processed.  It now processes the Spotify Zeroconf API status code from the JSON response instead of processing the HTTP request status code.  It has been found that some Spotify Connect manufacturers return different HTTP status codes than other manufacturers; but the Spotify Connect `status`, `statusString` and `spotifyError` JSON properties seem to be consistent across the board.
  * The underlying `spotifywebapiPython` update also filters out duplicate Spotify Connect Device entries for devices that have been grouped together.  For example, the "Bose-ST10-1" and "Bose-ST10-2" are grouped as a stereo pair; there will be two Zeroconf discovery result entries with different instance names, but their Zeroconf getInfo endpoint url will be the same.  This was causing two entries to appear in the device list, when there should have been only one.

###### [ 1.0.30 ] - 2024/06/22

  * Updated `config_flow` to utilize the HA shared Zeroconf instance.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.62.
  * The underlying `spotifywebapiPython` update fixes a potential memory leak with the Zeroconf discovery process.

###### [ 1.0.29 ] - 2024/06/21

  * Fixed a bug due to `SpotifyConnect` addon not properly returning a "Content-Type: application/json" header in it's Spotify Zeroconf API responses.  This was causing an error in the SpotifyPlus integration when trying to retrieve the Spotify Connect device list, and returning errors in the configuration options form.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.61.

###### [ 1.0.28 ] - 2024/06/19

  * Added service `get_spotify_connect_devices` that gets information about all available Spotify Connect player devices.
  * Added service `get_player_now_playing` that gets object properties currently being played on the user's Spotify account.
  * Added service `player_activate_devices` that activates all static Spotify Connect player devices, and (optionally) switches the active user context to the current user context.
  * Added service `player_resolve_device_id` that resolves a Spotify Connect device identifier from a specified device id, name, alias id, or alias name.  This will ensure that the device id can be found on the network, as well as connect to the device if necessary with the current user context. 
  * Added service `get_player_playback_state` that gets information about the user's current playback state, including track or episode, progress, and active device.
  * Added extra state attribute `media_context_content_id` that contains the Context Content ID of current playing context if one is active; otherwise, None.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.59.

###### [ 1.0.27 ] - 2024/06/12

  * Added extra state attribute `media_playlist_content_id` that contains the Content ID of current playing playlist context if one is active; otherwise, None.
  * Added property `media_player.media_playlist_content_id` that contains the Content ID of current playing playlist context if one is active; otherwise, None.
  * Added property `media_player.media_playlist_content_type` that contains the Content Type of current playing playlist if one is playing; otherwise, None.
  * Added property `media_player.media_playlist_description` that contains the Description of current playing playlist if one is playing; otherwise, None.
  * Added property `media_player.media_playlist_image_url` that contains the Image URL of current playing playlist if one is playing; otherwise, None.
  * Updated `use_ssl` description on all of the Zeroconf Device services.

###### [ 1.0.26 ] - 2024/06/10

  * Added service `zeroconf_device_connect` that calls the `addUser` Spotify Zeroconf API endpoint to issue a call to SpConnectionLoginBlob.  If successful, the associated device id is added to the Spotify Connect active device list for the specified user account.
  * Added service `zeroconf_device_disconnect` that calls the `resetUsers` Spotify Zeroconf API endpoint to issue a call to SpConnectionLogout.  The currently logged in user (if any) will be logged out of Spotify Connect, and the device id removed from the active Spotify Connect device list.
  * Removed service `zeroconf_device_resetusers` and replaced it with `zeroconf_device_disconnect`.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.48.

###### [ 1.0.25 ] - 2024/06/08

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.47.

###### [ 1.0.25 ] - 2024/06/08

  * Fixed a bug that was causing `ValueError: list.remove(x): x not in list` exceptions to be raised whenever the user changed configuration options for a service.  This started appearing with the HA 2024.6.1 release.

###### [ 1.0.24 ] - 2024/06/07

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.46.
  * Added the following requirements to manifest.json so that any dependency `ResolutionImpossible` errors can be quickly identified: 'oauthlib>=3.2.2', 'platformdirs>=4.1.0', 'requests>=2.31.0', 'requests_oauthlib>=1.3.1', 'zeroconf>=0.132.2'.  This bug bit me in the HA 2024.6.1 release when the HA devs upgraded the `requests` dependency to 2.32.3!  The System log was showing that the `spotifywebapiPython` library was the invalid dependency, but it was not - the REAL culprit was the `requests` dependency!

###### [ 1.0.23 ] - 2024/06/07

  * Re-updated underlying `spotifywebapiPython` package requirement to version 1.0.45.

###### [ 1.0.22 ] - 2024/06/07

  * Re-updated underlying `spotifywebapiPython` package requirement to version 1.0.44.

###### [ 1.0.21 ] - 2024/06/07

  * Fixed a bug that caused player state to return an error every 30 seconds when playing the Spotify DJ playlist.  As the Spotify Web API does not support retrieving the DJ playlist (`spotify:playlist:37i9dQZF1EYkqdzj48dyYq`), it simply returns a manually built representation of the Spotify DJ playlist with limited properties populated (uri, id, name, description, etc).  Note that Spotify DJ support is not supported (as of 2024/06/07) by the Spotify Web API (this includes starting play, retrieving playlist details, retrieving playlist items, etc).
  * Added service `zeroconf_discover_devices` to discover Spotify Connect devices on the local network via the ZeroConf (aka MDNS) service, and return details about each device. 
  * Added service `zeroconf_device_getinfo` to retrieve Spotify Connect device information from the Spotify Zeroconf API `getInfo` endpoint.
  * Added service `zeroconf_device_resetusers` to reset users for a Spotify Connect device by calling the Spotify Zeroconf API `resetUsers` endpoint.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.44.

###### [ 1.0.20 ] - 2024/06/06

  * Changed all `media_player.schedule_update_ha_state(force_refresh=True)` calls to `schedule_update_ha_state(force_refresh=False)` to improve performance.  Suggested by @bdraco, along with an explanation of why.  Thanks @bdraco!
  * Changed logic to call `session.hass.config_entries.async_update_entry` via a `hass.add_job` call instead of calling directly.  This fixes the issue of `Detected that custom integration 'spotifyplus' calls hass.config_entries.async_update_entry from a thread other than the event loop, which may cause Home Assistant to crash or data to corrupt` that was introduced with HA 2024.6 release.
  * Changed logic to access local file system files via a `hass.async_add_executor_job` call.  This fixes the issue of `Detected blocking call to open inside the event loop by custom integration 'X' ...` that was introduced with HA 2024.6 release.

###### [ 1.0.19 ] - 2024/05/03

  * Changed all `media_player.async_write_ha_state()` calls to `schedule_update_ha_state(force_refresh=True)` calls due to HA 2024.5 release requirements.  This fixes the issue of "Failed to call service X. Detected that custom integration 'Y' calls async_write_ha_state from a thread at Z. Please report it to the author of the 'Y' custom integration.".
  * Added more information to system health display (version, integration configs, etc).
  * Updated Python version from 3.11 to 3.12.3 due to HA 2024.5 release requirements.

###### [ 1.0.18 ] - 2024/04/25

  * Updated various `media_player` services that control playback to verify a Spotify Connect Player device is active.  If there is no active device, or the default device was specified (e.g. "*"), then we will force the configuration option default device to be used and transfer playback to it.  If an active device was found, then we will use it without transferring playback for services that do not specify a `deviceId` argument.  For services that can supply a `deviceId` argument, we will issue a transfer playback command if a device id (or name) was specified.

###### [ 1.0.17 ] - 2024/04/21

  * Added device name support to the following custom services that take a Spotify Connect Player `deviceId` argument for player functions.  You can now specify either a device id or device name in the `deviceId` argument to target a specific Spotify Connect Player device.  Services updated were: `player_media_play_context`, `player_media_play_track_favorites`, `player_media_play_tracks`, `player_transfer_playback`.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.43.

###### [ 1.0.16 ] - 2024/04/21

  * Added extra state attribute `spotifyplus_device_id` that lists the Spotify Connect Player device id that is in use.
  * Added extra state attribute `spotifyplus_device_name` that lists the Spotify Connect Player device name that is in use.
  * Refer to the [wiki documentation](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Media-Player-Service-Enhancements#state-custom-variables) page for more details about custom state variables.

###### [ 1.0.15 ] - 2024/04/05

  * Added `MediaPlayerEntityFeature.VOLUME_MUTE` support to handle volume mute requests.
  * Added `MediaPlayerEntityFeature.VOLUME_STEP` support to handle volume step requests.
  * Updated Media Browser logic to return an empty `BrowseMedia` object when ignoring Sonos-Card 'favorites' node requests, as a null object was causing numerous `Browse Media should use new BrowseMedia class` log warnings.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.42.

###### [ 1.0.14 ] - 2024/04/04

  * Added service `player_media_play_track_favorites` to play all track favorites for the current user.
  * Increased all browse media limits from 50 items to 150 items.
  * Updated Media Browser logic to ignore Sonos-Card 'favorites' node requests, as there is no Spotify direct equivalent.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.41.

###### [ 1.0.13 ] - 2024/03/28

  * Updated `_CallScriptPower` method to use the script uniqueid value (instead of the entity_id value) when calling the `turn_on` and `turn_off` scripts.

###### [ 1.0.12 ] - 2024/03/27

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.40.
  * Added service `turn_on` and `turn_off` support for the player.  Playback control is transferred to the player after turning on.  Configuration options support the execution of scripts to allow external devices to be powered on and off.  Refer to the [wiki documentation](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Media-Player-Service-Enhancements#turn-on--off) on how to configure this feature.
  * Added support for media controls to properly function when the Spotify Connect Player loses the active device reference.  For example, when the player goes into an `idle` state due to player pausing for extended period of time, you can now resume play without having to re-select the source (avoids `No active playback device found` errors).

###### [ 1.0.11 ] - 2024/03/24

  * Updated media_player SCAN_INTERVAL to 1 second to inform HA of Spotify status updates in near real time (e.g. pause, resume, next track, etc).
  * Updated `media_player.update` logic to only call the spotifywebapiPython `SpotifyClient.GetPlayerNowPlaying` every 30 seconds OR if a player command is issued (e.g. pause, play, next / previous track, seek, volume, etc) OR if the current track is nearing the end of play (e.g. next track in a playlist or queue).
  * This update adds a few more calls to the Spotify Web API, but not many.  The trade-off is near real-time updates of player status.
  * Added service `follow_playlist` to add the current user as a follower of a playlist.
  * Added service `unfollow_playlist` to remove the current user as a follower of a playlist
  * Added service `follow_users` to add the current user as a follower of one or more users.
  * Added service `unfollow_users` to remove the current user as a follower of one or more users.

###### [ 1.0.10 ] - 2024/03/20

  * Added service `follow_artists` to add the current user as a follower of one or more artists.
  * Added service `unfollow_artists` to remove the current user as a follower of one or more artists.
  * Added service `save_album_favorites` to save one or more items to the current user's album favorites.
  * Added service `remove_album_favorites` to remove one or more items from the current user's album favorites.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.37.
  * Updated service `playlist_create` to add the `image_path` argument to allow a cover art image to be assigned when a playlist is created.
  * Updated service `playlist_change` to add the `image_path` argument to allow a cover art image to be updated when a playlist details are updated.

###### [ 1.0.9 ] - 2024/03/19

  * Added service `playlist_create` to create a new Spotify playlist.
  * Added service `playlist_change` to change the details for an existing Spotify playlist.
  * Added service `playlist_cover_image_add` to replace the image displayed for a specified playlist ID.
  * Added service `playlist_items_clear` to remove (clear) all items from a user's playlist.
  * Added service `playlist_items_remove` to remove one or more items from a user's playlist.
  * Added service `save_track_favorites` to save one or more items to the current user's track favorites.
  * Added service `remove_track_favorites` to remove one or more items from the current user's track favorites.
  * Updated `media_player.play_media` method to better support `play_media` service enqueue features.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.36.

###### [ 1.0.8 ] - 2024/03/15

  * Added service `playlist_items_add` to add one or more items to a user's playlist.  Items are added in the order they are listed in the `uris` argument.

###### [ 1.0.7 ] - 2024/03/07

  * Updated service `service_spotify_player_media_play_context` to pause the Spotify Connect device before switching play context, and resuming after.
  * Updated service `service_spotify_player_media_play_tracks` to pause the Spotify Connect device before switching play context, and resuming after.
  * Updated media_player to inform HA of manual status updates as they happen (e.g. pause, resume, next track, etc).

###### [ 1.0.6 ] - 2024/03/05

  * Updated service `player_transfer_playback` schema to make the `device_id` argument optional instead of required.  This allows the active spotify connect player to be used (if desired) when transferring playback.
  * commented out the `ignore: "brands"` in validate.yaml, as brands have been added for the integration.

###### [ 1.0.5 ] - 2024/03/02

  * Added configuration option `default_device` to allow a user to specify a default Spotify Connect device to use when one is not active.
  * Added service `player_media_play_context` to start playing one or more tracks of the specified context on a Spotify Connect device.
  * Added service `player_media_play_tracks` to start playing one or more tracks on a Spotify Connect device.
  * Added service `player_transfer_playback` to transfer playback to a new Spotify Connect device and optionally begin playback.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.33.

###### [ 1.0.4 ] - 2024/03/01

  * Added service `search_albums` to search the Spotify catalog for matching album criteria.
  * Added service `search_artists` to search the Spotify catalog for matching artist criteria.
  * Added service `search_audiobooks` to search the Spotify catalog for matching audiobook criteria.
  * Added service `search_episodes` to search the Spotify catalog for matching episode criteria.
  * Added service `search_shows` to search the Spotify catalog for matching show (aka podcast) criteria.
  * Added service `search_tracks` to search the Spotify catalog for matching track criteria.
  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.32.

###### [ 1.0.3 ] - 2024/02/28

  * Updated service `get_show_episodes` to include the `limit_total` argument.
  * Added service `get_player_queue_info` to retrieve the player queue information.
  * Added service `get_player_devices` to retrieve player device list.

###### [ 1.0.2 ] - 2024/02/28

  * Updated underlying `spotifywebapiPython` package requirement to version 1.0.31.

###### [ 1.0.1 ] - 2024/02/25

  * Version 1 initial release.

</span>