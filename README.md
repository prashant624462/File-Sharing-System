# Data Sharing: QR Code File Transfer

Share a folder from your Windows PC with your phone or another computer over the same network. Run the script, scan the QR code, and browse or download the files. No cables or cloud uploads needed.

## Features

- Serves any folder on your PC over HTTP using Python’s built-in web server
- Detects your local IP address automatically
- Generates a QR code so you don’t have to type the address
- Opens a simple web page on the PC that displays the QR code

## Project structure

| File | Purpose |
|---|---|
| `DataDemons.py` | Main script: starts the server and creates the QR code |
| `index.html` | Page that displays the QR code |
| `style.css` | Styling for the page |
| `bg1.jpg.jpeg` | Background image (rename to `bg1.jpg`, see setup) |

## Requirements

- Windows
- Python 3
- The `pyqrcode` and `pypng` packages
- Both devices connected to the same Wi-Fi or local network
- An internet-capable network route (used to detect your local IP address)

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
   ```

2. Install the dependencies:

   ```bash
   pip install pyqrcode pypng
   ```

3. Rename `bg1.jpg.jpeg` to `bg1.jpg`.

4. In `DataDemons.py`, update the three `shutil.copy` lines. They currently point to `C:/Users/ACER/Desktop/File Transfer/`. Replace this with the folder where you saved the project.

## Usage

1. Run the script:

   ```bash
   python DataDemons.py
   ```

2. The script waits for input without showing a prompt. Type the full path of the folder you want to share, then press Enter:

   ```text
   C:\Users\YourName\Documents\Share
   ```

3. A page with a QR code opens in your browser.
4. Scan the code with your phone, or type the address shown in the terminal (port `8010`).
5. Press `Ctrl + C` to stop the server.

## Things to know

- **Security:** there is no password or encryption. Anyone on the same network who has the address can view and download everything in the shared folder. Use it only on trusted networks, and don’t share folders with private files.
- **Files added to your folder:** the script writes `file.html`, `style.css`, `bg1.jpg` and `myqr.svg` into the shared folder, overwriting files with the same names.
- **One-way transfer:** other devices can download files but can’t upload them.
- If the shared folder has its own `index.html`, visitors see that page instead of the file list.

## Troubleshooting

| Problem | What to try |
|---|---|
| Phone can’t open the page | Check both devices are on the same network, and allow Python through Windows Firewall |
| `FileNotFoundError` | Check the folder path you typed and the paths in the `shutil.copy` lines |
| Port already in use | Change `PORT = 8010` to another number |
