# YouTube Mashup Creator

A Python application that creates mashups from YouTube videos. Available as both a command-line tool and a web service.

## 📋 Features

### Program 1: Command Line Interface
- Download N videos from YouTube for any singer
- Convert videos to audio (MP3)
- Cut first Y seconds from each audio
- Merge all clips into a single mashup file
- Comprehensive error handling and validation

### Program 2: Web Service
- User-friendly web interface
- Email delivery of mashup files
- Background processing
- Real-time validation
- Beautiful, responsive design

## 🛠️ Installation

### Prerequisites
- Python 3.8 or higher
- FFmpeg (required for audio processing)

### Install FFmpeg

**On Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install ffmpeg
```

**On macOS:**
```bash
brew install ffmpeg
```

**On Windows:**
Download from [FFmpeg official website](https://ffmpeg.org/download.html) and add to PATH.

### Install Python Dependencies

```bash
pip install -r requirements.txt --break-system-packages
```

Or install individually:
```bash
pip install yt-dlp pydub flask flask-mail --break-system-packages
```

## 🚀 Usage

### Program 1: Command Line

**Basic Usage:**
```bash
python 101556.py <SingerName> <NumberOfVideos> <AudioDuration> <OutputFileName>
```

**Example:**
```bash
python 101556.py "Sharry Maan" 20 20 101556-output.mp3
```

**Parameters:**
- `SingerName`: Name of the singer/artist (use quotes for multi-word names)
- `NumberOfVideos`: Number of videos to download (must be > 10)
- `AudioDuration`: Duration in seconds to cut from each video (must be > 20)
- `OutputFileName`: Name of the output mashup file

**Examples:**
```bash
# Create a 20-video mashup with 30-second clips
python 101556.py "Arijit Singh" 20 30 arijit-mashup.mp3

# Create a 15-video mashup with 25-second clips
python 101556.py "Ed Sheeran" 15 25 ed-sheeran-mix.mp3

# Create a large mashup with 50 videos
python 101556.py "Taylor Swift" 50 20 taylor-mega-mashup.mp3
```

### Program 2: Web Service

**Start the Server:**
```bash
python app.py
```

**Access the Web Interface:**
Open your browser and navigate to:
```
http://localhost:5000
```

**Configure Email Settings:**

Before running the web service, update the email configuration in `app.py`:

```python
app.config['MAIL_SERVER'] = 'smtp.gmail.com'
app.config['MAIL_PORT'] = 587
app.config['MAIL_USE_TLS'] = True
app.config['MAIL_USERNAME'] = 'your-email@gmail.com'  # Your email
app.config['MAIL_PASSWORD'] = 'your-app-password'      # Your app password
app.config['MAIL_DEFAULT_SENDER'] = 'your-email@gmail.com'
```

**For Gmail:**
1. Enable 2-factor authentication
2. Generate an App Password (Google Account Settings → Security → App Passwords)
3. Use the app password in the configuration

## 📁 File Structure

```
.
├── 101556.py              # Command-line program
├── app.py                 # Web service application
├── templates/
│   └── index.html        # Web interface template
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## ⚙️ How It Works

### Command Line Program Flow:
1. **Validation**: Checks all input parameters
2. **Download**: Searches YouTube and downloads N videos
3. **Convert**: Extracts audio and converts to MP3
4. **Cut**: Trims each audio to Y seconds
5. **Merge**: Combines all clips into one file
6. **Cleanup**: Removes temporary files

### Web Service Flow:
1. **User Input**: Web form with validation
2. **Background Processing**: Runs mashup creation in separate thread
3. **Email**: Sends completed mashup to user's email
4. **Auto-cleanup**: Removes files after sending

## 🔧 Error Handling

Both programs include comprehensive error handling for:
- Invalid parameters (wrong types, out of range values)
- Network errors during download
- Audio processing errors
- File system errors
- Email sending failures (web service)

## ✨ Features

### Command Line Program:
- ✅ Beautiful progress indicators
- ✅ Detailed error messages
- ✅ File size and duration information
- ✅ Automatic cleanup of temporary files
- ✅ Graceful handling of keyboard interrupts

### Web Service:
- ✅ Modern, responsive UI
- ✅ Real-time form validation
- ✅ Loading indicators
- ✅ Success/error notifications
- ✅ Email delivery with attachment
- ✅ Background processing

## 🐛 Troubleshooting

### "FFmpeg not found" error:
Make sure FFmpeg is installed and in your system PATH.

### Download errors:
- Check your internet connection
- Try with a different singer name
- Reduce the number of videos

### Email not sending (Web service):
- Verify SMTP settings
- Check firewall/antivirus settings
- Ensure app password is correct
- Try with a different email provider

### Audio processing errors:
- Ensure sufficient disk space
- Check file permissions
- Verify audio duration is reasonable

## 📝 Example Output

### Command Line:
```
============================================================
               YOUTUBE MASHUP CREATOR
============================================================

Configuration:
  Singer: Sharry Maan
  Number of videos: 20
  Audio duration: 20 seconds
  Output file: 101556-output.mp3

============================================================
Searching for 'Sharry Maan' videos on YouTube...
============================================================

Downloading 20 videos...
[download] Downloading video 1 of 20
...
✓ Successfully downloaded 20 audio files!

============================================================
Cutting first 20 seconds from each audio file...
============================================================

Processing file 1/20: 00001.mp3
...
✓ Successfully cut 20 audio files!

============================================================
Merging all audio files into '101556-output.mp3'...
============================================================

Adding file 1/20 to mashup...
...
Exporting final mashup...

============================================================
✓ MASHUP CREATED SUCCESSFULLY!
============================================================
Output file: 101556-output.mp3
File size: 12.45 MB
Duration: 400 seconds (6.7 minutes)
============================================================

Cleaning up temporary files...
✓ Cleanup completed!

🎵 All done! Enjoy your mashup! 🎵
```

## 🙏 Credits

- **yt-dlp**: YouTube video downloader
- **pydub**: Audio processing
- **Flask**: Web framework
- **Flask-Mail**: Email functionality

## 📄 License

This project is for educational purposes.

## 👨‍💻 Author

Student Roll Number: 101556

## 🎯 Assignment Requirements

✅ **Program 1 Requirements:**
- Downloads N videos (N > 10) ✓
- Converts to audio ✓
- Cuts Y seconds (Y > 20) ✓
- Merges into single file ✓
- Command line interface ✓
- Error handling ✓

✅ **Program 2 Requirements:**
- Web service interface ✓
- Singer name input ✓
- Number of videos input ✓
- Duration input ✓
- Email delivery ✓
- User-friendly interface ✓

## 🎬 Demo Video Creation

To create a demo video of your assignment:

1. **Record Command Line Program:**
   ```bash
   python 101556.py "Sharry Maan" 15 25 demo-output.mp3
   ```

2. **Record Web Service:**
   - Start the server
   - Fill in the form
   - Show the email received

3. **Show Code:**
   - Brief walkthrough of key functions
   - Explain error handling

## 💡 Tips

1. **For faster testing:** Use smaller values (e.g., 11 videos, 21 seconds)
2. **For best quality:** Use higher durations (30-40 seconds)
3. **Popular singers:** Work better due to more available videos
4. **Disk space:** Ensure you have enough space for downloads
5. **Internet:** Stable connection required for downloads

## 🔄 Future Enhancements

Potential improvements:
- Add support for playlists
- Video quality selection
- Audio format options (AAC, FLAC, etc.)
- Progress tracking in web interface
- Download history
- User accounts
- Shareable mashup links
- Audio effects (fade in/out, crossfade)
- Multiple singer mixing

---

**Happy Mashing! 🎵**
