Fixed issues:
  - Empty list placeholder appears when list is not empty ([#6](../issues/6));
  - Workaround for Android microphone issue;
  - FLAC file now gets removed if a call was not answered.

New features:
  - Choosing of save location and relocating already recorded files;
  - Choosing sampling rate and FLAC compression level.

Default sampling rate was reduced to 32 kHz. Using sampling rates other than 44.1 and 32 kHz is possible but may yield side effects when playing back using the call recorder UI (see [Known Issues](#known-issues))
