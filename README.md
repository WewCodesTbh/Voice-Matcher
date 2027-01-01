Instructions on use are written in the widget. 

Upon loading a check is performed to ensure you have all the required python packages installed, if you don't the widget will list the missing packages and ask to automatically install them for you.

Press "Record" to begin the recording, press the button again to stop.
Likewise Press the play button to begin playback, press it again to stop.
The delete button removes all .wav files in the recordings folder.
The two sliders adjust the maximum and minimum frequencies that appear in the spectrogram, respectively - it is unadvised to try and compare two different spectrograms where these limits differ.

PLAYBACK IS ONLY SUPPORTED FOR UNCOMPRESSED .WAV

Settings:
"offset limit"/"lower limit range"/"upper limit range" adjust the ranges for the sliders in the app.
"recording file name" is the default name for the stored recording files that the time stamp is appended to
"overwrite recordings" when false saves each recording to a new timestamped file, when true all recordings are saved to "[recording file name].wav"
"blend types" when false the app stores only the most recent recording and an audio file for comparison, when set to true the app compares the 2 most recent loaded and/or recorded files instead. 
"audio files" sets the number of audio files able to be stored for playback, must be at least two; the compare button will only compare the two most recently set pieces of audio
"spectrogram resolution (ms)" sets the horizontal resolution of the generated spectrograms in milliseconds 
