# 🧮 Maths-Tutor

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Python 3](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![GTK 3](https://img.shields.io/badge/GTK-3.0-green.svg)](https://www.gtk.org/)

**Maths-Tutor** is an accessible educational game designed to enhance mathematical calculation abilities through an enjoyable and interactive gaming experience. The application is fully accessible, making it an ideal learning tool for both sighted users and those with visual impairments who use screen readers.

![Maths-Tutor Icon](icon.png)

---

## ✨ Features

### 🎯 Core Features
- **Multiple Mathematical Operations**: Addition, Subtraction, Multiplication, Division, and Percentage
- **Five Difficulty Levels**: Simple, Easy, Medium, Hard, and Challenging
- **Adaptive Learning**: Performance-based progression that adjusts question difficulty
- **Instant Feedback**: Real-time scoring and performance evaluation

### ♿ Accessibility Features
- **Full Screen Reader Support**: Built-in text-to-speech using Speech Dispatcher
- **Multiple Speech Synthesizers**: Supports eSpeak, eSpeak-NG, and other speech engines
- **Keyboard Shortcuts**: Complete keyboard navigation for accessibility
- **Audio Feedback**: Sound effects for questions, answers, and achievements

### 🌍 Multilingual Support
- English
- Hindi (हिन्दी)
- Tamil (தமிழ்)
- Malayalam (മലയാളം)
- Arabic (العربية)
- Sanskrit (संस्कृतम्)

---

## � Installation

### 🐧 Linux (Debian/Ubuntu)

```bash
# 1. Install dependencies
sudo apt update
sudo apt install python3 python3-gi python3-speechd speech-dispatcher \
    python3-pygame gir1.2-gtk-3.0 gir1.2-gst-1.0 gstreamer1.0-tools \
    gstreamer1.0-plugins-base gstreamer1.0-plugins-good espeak-ng

# 2. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 3. Install system-wide
sudo python3 setup.py install --install-data=/usr

# 4. Run the application
maths-tutor
```

### 🐧 Linux (Fedora/RHEL/CentOS)

```bash
# 1. Install dependencies
sudo dnf install python3 python3-gobject python3-speechd speech-dispatcher \
    python3-pygame gtk3 gstreamer1 gstreamer1-plugins-base \
    gstreamer1-plugins-good espeak-ng

# 2. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 3. Install system-wide
sudo python3 setup.py install --install-data=/usr

# 4. Run the application
maths-tutor
```

### 🐧 Linux (Arch Linux/Manjaro)

```bash
# 1. Install dependencies
sudo pacman -S python python-gobject python-pygame gtk3 gstreamer \
    gst-plugins-base gst-plugins-good espeak-ng speech-dispatcher

# 2. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 3. Install system-wide
sudo python3 setup.py install --install-data=/usr

# 4. Run the application
maths-tutor
```

### 🐧 Linux (openSUSE)

```bash
# 1. Install dependencies
sudo zypper install python3 python3-gobject python3-pygame gtk3 \
    gstreamer gstreamer-plugins-base gstreamer-plugins-good \
    espeak-ng speech-dispatcher

# 2. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 3. Install system-wide
sudo python3 setup.py install --install-data=/usr

# 4. Run the application
maths-tutor
```

### 🪟 Windows (WSL - Windows Subsystem for Linux)

```bash
# 1. Install WSL with Ubuntu (Run in PowerShell as Administrator)
wsl --install -d Ubuntu

# 2. Open Ubuntu WSL terminal and run:
sudo apt update
sudo apt install python3 python3-gi python3-speechd speech-dispatcher \
    python3-pygame gir1.2-gtk-3.0 gir1.2-gst-1.0 gstreamer1.0-tools \
    gstreamer1.0-plugins-base gstreamer1.0-plugins-good espeak-ng

# 3. Clone and install
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor
sudo python3 setup.py install --install-data=/usr

# 4. Run (requires X server like VcXsrv or WSLg)
maths-tutor
```

### 🍎 macOS

> ⚠️ **Note**: macOS support is experimental due to GTK and Speech Dispatcher dependencies.

```bash
# 1. Install Homebrew (if not installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Install dependencies
brew install python3 gtk+3 pygobject3 gstreamer gst-plugins-base \
    gst-plugins-good espeak-ng

pip3 install pygame

# 3. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 4. Run from source (see "Run Without Installation" section below)
```

---

## 🔧 Run Without Installation (All Platforms)

If you prefer not to install system-wide, you can run directly from source:

```bash
# 1. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 2. Install Python dependencies (after installing system GTK/GStreamer)
pip3 install pygame

# 3. Edit MathsTutor/global_var.py to use local paths:
#    Change these lines:
#    data_dir = "/usr/share/maths-tutor"
#    locale_dir = "/usr/share/locale"
#    
#    To (replace with your actual path):
#    data_dir = "/home/YOUR_USERNAME/maths-tutor"
#    locale_dir = "/home/YOUR_USERNAME/maths-tutor/locale"

# 4. Run the application
python3 maths-tutor
```

---

## 📦 Building Debian Package (Optional)

For Debian/Ubuntu users who want to create a `.deb` package:

```bash
# 1. Install build tools
sudo apt install build-essential devscripts debhelper dh-python

# 2. Clone the repository
git clone https://github.com/zendalona/maths-tutor.git
cd maths-tutor

# 3. Build the package
dpkg-buildpackage -us -uc -b

# 4. Install the generated package
sudo dpkg -i ../maths-tutor_*.deb

# 5. Fix any missing dependencies
sudo apt-get install -f
```

---

## 🎮 How to Use

### Getting Started

1. **Launch the Application**: Run `maths-tutor` or find it in your application menu
2. **Select Language**: Choose your preferred interface language on first launch
3. **Press Enter**: Start the game from the welcome screen

### Game Controls

| Key | Action |
|-----|--------|
| `Enter` | Submit answer / Start game / Proceed to next level |
| `Space` | Replay current question |
| `Shift` | Hear question in verbose mode (digit by digit) |
| `Semicolon (;)` | Decrease speech rate |
| `Apostrophe (')` | Increase speech rate |
| `Alt + S` | Toggle settings panel |

### Settings Panel

Access the settings panel using `Alt + S` to:

1. **Select Operation**: Choose from Addition, Subtraction, Multiplication, Division, or Percentage
2. **Select Difficulty Level**: Simple → Easy → Medium → Hard → Challenging
3. **Load Custom Questions**: Import your own question files
4. **Configure Speech**: Choose speech synthesizer, language, and voice
5. **Reset Settings**: Restore default configuration

### Scoring System

Your performance is rated based on speed and accuracy:

| Rating | Criteria | Points |
|--------|----------|--------|
| 🌟 **Excellent** | Answer in < 50% of allotted time | +50 |
| ⭐ **Very Good** | Answer in < 75% of allotted time | +40 |
| 👍 **Good** | Answer within allotted time | +30 |
| 👌 **Fair** | Answer within 125% of allotted time | +20 |
| ✓ **Okay** | Answer beyond allotted time | +10 |
| ❌ **Wrong** | Incorrect answer | -10 |

### Progression System

- The game adapts to your performance level
- Consistent excellent performance skips easier questions
- Struggling triggers additional practice on similar questions
- Complete all levels of an operation to advance to the next operation

---

## 📁 Project Structure

```
maths-tutor/
├── MathsTutor/                 # Main Python package
│   ├── __init__.py
│   ├── main.py                 # Main application window and game selection
│   ├── tutor.py                # Core game logic and question handling
│   ├── speech.py               # Text-to-speech integration
│   ├── preferences.py          # User preferences management
│   └── global_var.py           # Global configuration variables
├── lessons/                    # Question files for each operation/level
│   ├── add_simple.txt          # Addition - Simple level
│   ├── add_easy.txt            # Addition - Easy level
│   ├── sub_*.txt               # Subtraction levels
│   ├── mul_*.txt               # Multiplication levels
│   ├── div_*.txt               # Division levels
│   └── per_*.txt               # Percentage levels
├── images/                     # Animated GIF images for feedback
├── sounds/                     # OGG audio files for feedback
├── locale/                     # Translation files (.mo)
├── po/                         # Translation source files (.po)
├── debian/                     # Debian packaging files
├── setup.py                    # Installation script
├── maths-tutor                 # Main executable script
├── maths-tutor.desktop         # Desktop entry file
├── icon.png                    # Application icon
└── user-manual.html            # User documentation
```

---

## 📝 Creating Custom Question Files

You can create your own question files to practice specific math problems. The format is:

```
question===time===sound_mode
```

### Question Syntax

| Symbol | Meaning | Example |
|--------|---------|---------|
| `:` | Range (random number between) | `1:9` → random 1-9 |
| `,` | List (random from list) | `2,4,6` → picks 2, 4, or 6 |
| `;` | Multiplier (multiple from range) | `5;1;10` → 5×(1-10) |

### Operators
- `+` Addition
- `-` Subtraction
- `*` Multiplication
- `/` Division
- `%` Percentage

### Sound Mode
- `0` - Read question as text
- `1` - Play bell sounds for numbers (great for beginners!)

### Examples

```
# Simple addition: random number 1-5 plus random number 1-5
1:5+1:5===10===0

# Tables practice: 7 times random 1-10
7*1:10===15===0

# Bell counting (plays 3 bells, user counts)
3===10===1

# Random from list: either 10, 20, or 30 plus 5
10,20,30+5===12===0

# Percentage: random% of random number
10:50%100:200===20===0
```

### Loading Custom Files

1. Open Settings (`Alt + S`)
2. Click "Load Questions"
3. Select your `.txt` file
4. Start playing!

---

## ⚙️ Configuration

User preferences are stored in `~/.maths-tutor.cfg`:

```ini
[general]
operator = 0          # 0=Add, 1=Sub, 2=Mul, 3=Div, 4=Percent
level = 0             # 0=Simple to 4=Challenging
language = 0          # Interface language index
remember_language = 0 # 1 to skip language dialog

[speech]
synthesizer = 0       # Speech synthesizer index
language = 0          # Speech language index
person = 0            # Voice/person index
rate = 50             # Speech rate (0-100)
```

---

## 🔧 Development

### Running from Source

```bash
# Edit MathsTutor/global_var.py to use local paths:
data_dir = "/path/to/maths-tutor"
locale_dir = "/path/to/maths-tutor/locale"

# Run the game
python3 -m MathsTutor.main
```

### Building Translations

```bash
# Generate .pot template
xgettext -o po/Maths-Tutor.pot MathsTutor/*.py

# Update existing translations
msgmerge -U po/ml.po po/Maths-Tutor.pot

# Compile translations
msgfmt -o locale/ml/LC_MESSAGES/Maths-Tutor.mo po/ml.po
```

---

## ❓ Troubleshooting

### Common Issues

| Problem | Solution |
|---------|----------|
| `ModuleNotFoundError: No module named 'gi'` | Install `python3-gi` (Debian/Ubuntu) or `python3-gobject` (Fedora) |
| `ModuleNotFoundError: No module named 'speechd'` | Install `python3-speechd` and `speech-dispatcher` |
| `ModuleNotFoundError: No module named 'pygame'` | Run `pip3 install pygame` |
| No sound output | Ensure GStreamer plugins are installed |
| Speech not working | Start speech-dispatcher: `speech-dispatcher -d` |
| `command not found: dpkg-buildpackage` | Install build tools: `sudo apt install devscripts` |

### Verify Dependencies

```bash
# Check Python modules
python3 -c "import gi; print('GTK OK')"
python3 -c "import pygame; print('Pygame OK')"
python3 -c "import speechd; print('Speech OK')"
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/amazing-feature`)
3. **Commit** your changes (`git commit -m 'Add amazing feature'`)
4. **Push** to the branch (`git push origin feature/amazing-feature`)
5. **Open** a Pull Request

### Areas for Contribution
- New translations
- Additional question sets
- Accessibility improvements
- Bug fixes and optimizations

---

## 👥 Credits

### Authors
- **Roopasree A P** - Original author (2022-2023)
- **Greeshna Sarath** - Development (2023-2024)
- **Nalin Sathyan** - Maintenance (2024-2025)

### Contributors
- Dr. Saritha Namboodiri
- K. Sathyaseelan
- Mukundhan Annamalai
- Ajayakumar A
- Subha I N
- Bhavya P V
- Abhirami T
- Ajay Kumar M
- Saheed Aslam M
- Dr. Rajakrishnan V. K.
- Girish KK
- Suresh S

### Supervised by
**[Zendalona](https://zendalona.com)** (2022-2024)

---

## 📄 License

This project is licensed under the **GNU General Public License v3.0** - see the [LICENSE](https://www.gnu.org/licenses/gpl-3.0.html) file for details.

---

## 🔗 Links

- **Homepage**: [https://zendalona.com/accessible-maths-tutor](https://zendalona.com/accessible-maths-tutor)
- **Repository**: [https://github.com/zendalona/maths-tutor](https://github.com/zendalona/maths-tutor)
- **Bug Reports**: [https://github.com/zendalona/maths-tutor/issues](https://github.com/zendalona/maths-tutor/issues)

---

<p align="center">
  Made with ❤️ for accessible education
</p>
