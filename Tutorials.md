aTrain offers a number of different output formats, including the __maxqda_ output file for integration in several widely used qualitative data analysis software packages, including MAXQDA, ATLAS.ti, and [NVivo](https://help-nv.qsrinternational.com/15/win/Content/files/import-audio-video-transcripts.htm) for Windows. This allows you to sync the timestamps of the transcripts with the original audio or video file, so you can click a text passage to play the corresponding audio/video.


# MAXQDA
Start by importing the __maxqda output file from aTrain via **Import - Transcripts** and select "**Transcript with Timestamps**":

![maxqda_1](https://github.com/BANDAS-Center/aTrain/assets/118339672/9f6343cd-8622-4e10-a965-f794539f027f)

Select the transcript file in the file browser opened by MAXQDA. You will then be prompted to select the media file of the transcript. Select the media file in the file browser again. MAXQDA now imports the transcript and matches the timestamps with the media file. Clicking the clock symbols on the left border of the transcript now plays the corresponding audio.

![maxqda3](https://github.com/BANDAS-Center/aTrain/assets/118339672/11e8b7ea-ad30-4fc0-b22b-b4ef08275c26)

# NVivo
Import the audio or video file into Documents. Open the file (double-click), then choose **Edit**, and then **Transcript** (only appears if Edit button is active), then **Import Rows**.

![Import Transcript](https://github.com/ppival/aTrain/blob/ea48db2c2e0aba15f1abf94a25af6f7d3de5c66b/docs/images/ImportTranscript.png)

Import the _maxqda.txt output file from aTrain and select "**Timestamp**" next to "Create one transcript row for each..."

![NVivo Timestamp](https://github.com/ppival/aTrain/blob/496df1c773c0986de6a93cdb2357a2dd45185f54/docs/images/timestamp.png)

Turn off Edit mode by clicking the Edit button again. You can now code the text in the Content column as you would any other text, and you can either listen to the whole recording or right-click any row and choose to **Play Selected Rows**.

![Play](https://github.com/ppival/aTrain/blob/ddb2d4bfb140626d2301fc2ebdd59bff7466aaf3/docs/images/PlayTranscript.png)

NVivo for macOS can also import these transcripts, but not as they are output by aTrain. You need to remove the [] from around each time stamp that starts a new paragraph. You could search and replace **all** [], but you might end up with many more transcript rows than you want. To get one row per speaker, you'd need to remove the timestamps _within_ each section, OR remove only the [] from each leading timestamp. More information on [importing transcripts in macOS](https://help-nv.qsrinternational.com/15/mac/Content/files/import-audio-video-transcripts.htm?Highlight=transcripts#Importatranscript). 


