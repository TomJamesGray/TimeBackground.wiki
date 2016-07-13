## TimeBackground wiki
Note: This is still under development so some features aren't fully implemented such as the 'time' aspect

***




### Basic usage:
The program can be invoked either by calling `python main.py` or running it after making it executable by running `chmod +x main.py` then calling `./main.py`. For the purposes of this wiki it will be assumed that you are running it by calling `./main.py` however it really doesn't matter very much.

The basic syntax is:
```
./main.py width height fileName -s --theme=theme-name 
```
* Width and height are required 
* The `-s` flag means that super-sampling is enabled, this should act as a basic form of anti-aliasing
* The `--theme=` flag specifies the theme that is going to be used, found in the `config.ini` file, if this flag is not used the default theme will be used (theme-default)

For example to make a image 1920x1080px using the theme "night" and saving the image as night.png you would run:
```
./main.py 1920 1080 night.png --theme=theme-night
```
