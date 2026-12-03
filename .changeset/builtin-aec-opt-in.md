---
webrtc-sys: patch
libwebrtc: patch
livekit: patch
---

Gate built-in AEC availability behind an opt-in permission flag in `AdmProxy` (disabled by default) so WebRTC's voice engine stays on software APM unless the application requests hardware echo cancellation via `PlatformAudio::configure_audio_processing` or `PlatformAudio::set_echo_cancellation`. `PlatformAudio::is_hardware_aec_available` continues to report raw platform hardware availability.
