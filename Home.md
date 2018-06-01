Welcome to the YoutubeDownloader wiki!

The purpose of the app is to download an entire playlist as mp3 format files, with a single command.

### Prerequisites
You need to have installed pyhton3.3. Might work with python3.*   
You need to have ffmpeg library for your system arhitecture.   
You need to have linux. (At least for the moment)   

To update youtube_dl library, replace this folder with the same folder from Youtube_dl github [repository](https://github.com/rg3/youtube-dl/).

### Run
To run the app use:  
`python3.3 Downloader.py [youtube_url]`

The process will follow these steps:
- download playlist metadata
- apply filters given in the program arguments (see section below)
- download the playlist items
- convert files to mp3 format
- removes original, not converted files

### Program arguments
--search=SearchKey Selects only the songs that contains one of the given strings.   
Examples:   
`python3.3 Downloader.py [youtube_url] --search=key`   
`python3.3 Downloader.py [youtube_url] --search='key1 key2'`

--min Adds a minimum index. No songs with the playlist index smaller than this will be downloaded. The default is 0(Obviously). This index is included.

--max Adds a maximum index. No songs with the playlist index grater than this will be downloaded. The default is 999. This index is included.
Examples:   
`python3.3 Downloader.py [youtube_url] --min=90`   
`python3.3 Downloader.py [youtube_url] --min=90 --max=100`

Feel free to improve and enjoy.