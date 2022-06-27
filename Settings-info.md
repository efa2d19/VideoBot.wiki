## Settings info


* CLIENT_ID, CLIENT_SECRET: str, str
> Your reddit Application info\
> >See this: [How to create Reddit application?](https://github.com/Drugsosos/VideoBot/wiki/How-to-create-Reddit-application%3F)

* SUBREDDIT: str | None
> Subreddit you want to use (*blank / random for random subreddit)

* SUBMISSION: str | None
> The submission you want to use
> >Use link (with https in it) or id or leave *blank (default)

* SUBMISSION_SETTINGS: str
> You can rather use hot or top here
> >HOT - write hot and limit of posts to be loaded (in real numbers); for example: 'hot 50'
> 
> >TOP - write top and period (all, day, hour, month, week, year); for example: 'top all'

* MIN_UPVOTES: int
> Minimal upvotes on a post / submission

* FINAL_VIDEO_LENGTH: str
> Max length of video in seconds

* MANUAL_MODE: bool | None
> Confirm submission and / or comments by hand
> >Put anything to enable or leave *blank (default: True)

* TTS_VOICE: str
> Changes voice of TTS
> > Pick one from src/audio/tts/ValidVoices or leave default

* ALLOW_NSFW: bool
> Allow NSFW submission to be in the video

* PROFANE_FILTER: bool
> Removes inappropriate language from texts

* DARK_THEME: bool
> Enable dark mode in reddit (dark theme screenshots)

* MIN_COMMENT_LENGTH: int
> Minimal length of comments

* MAX_COMMENT_LENGTH: int
> Maximal length of comments

* NUM_OF_COMMENTS: int
> Number of comments to be loaded\
> (the lower, the less memory will be used)


### ALL OTHER SETTING NOT SO NECESSARY
### BUT NO ONE CAN STOP YOU FROM CHANGING THEM (:


* OPACITY: int
> Opacity of screenshots (in percents)

* VIDEO_WIDTH: int
* VIDEO_HEIGHT: int
> Video's resolution\
> (you can swap 'em for horizontal video)
 
* TIME_BEFORE_FIRST: float
> Time before first picture in the video (in seconds)

* TIME_BEFORE_TTS: float
> Time offset for tts to kick in before every screenshot (in seconds)

* TIME_BETWEEN_PICTURES: float
> Time between every picture (in seconds)

* BACK_MUSIC_VOLUME: int
> Volume of background audio (in percents)

* DELAY_BEFORE_END: int
> Time w/o content before video end (in seconds)

* FINAL_VIDEO_NAME: str | None
> Final video name w/o extension
> > Leave *blank for submission name or change it

* YT_BACK_VIDEO: str | None
> Changes background video (if not blank, background_video_query disables)
> >Leave *blank for random or put your own link here

* BACK_VIDEO_QUERY: str | None
> Searches youtube for background video
> > Leave blank for random Minecraft parkour video or put video title here


* ENABLE_BACK_AUDIO: bool
> If enabled there will be background audio

* YT_BACK_AUDIO: str | None
> Changes background audio (if not blank, background_video_query disables)
> > Leave *blank for random or put your own link here

* BACK_AUDIO_QUERY: str | None
> Searches YouTube for background audio
> >Leave blank for random lofi hip hop or put video title here

