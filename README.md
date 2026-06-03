🚀 MetaGen Pro - Offline Auto Metadata Generator

MetaGen Pro is a powerful, 100% offline, browser-based tool designed for stock photographers, digital artists, and prompt engineers. It automates the generation of highly detailed titles, keywords, and AI image prompts using local Large Language Models (LLMs) via LM Studio.

Not only does it generate metadata, but it also embeds the EXIF and XMP metadata directly into your JPEG images—making them instantly ready for platforms like Adobe Stock, Shutterstock, Lightroom, and Windows File Explorer.

✨ Key Features

🧠 Local AI Processing: Connects to any local Vision Model via LM Studio. 100% private, no cloud uploads required.

💾 Direct Metadata Embedding: Automatically writes generated Titles, Keywords, and Prompts directly into the image's EXIF and XMP data (compatible with Adobe software and Windows properties).

🚀 Auto-Save & Crash Prevention: Built to handle massive batches (1000+ images). The Auto-Save feature writes processed images directly to your local drive and clears RAM instantly, preventing browser crashes.

📜 Session History: Never lose your data. Built-in IndexedDB database automatically backs up your generated CSVs from past sessions.

📦 Bulk Export Options: Export your metadata as a well-formatted CSV or download all processed images in a single ZIP file.

🎨 Modern Glassmorphism UI: Beautiful, responsive UI built with Tailwind CSS featuring Dark/Light mode and interactive animations.

🌍 Bilingual Support: Seamlessly toggle between English and Bengali interfaces.

🎯 Custom Generation Rules: Fine-tune maximum title lengths, exact keyword counts, and include/exclude specific keywords dynamically.


============================================

🛠️ Prerequisites & Setup Guide

To run MetaGen Pro, you will need to run a local AI server using LM Studio. Follow these steps to get everything working perfectly:

Step 1: Install LM Studio & Download a Vision Model

Download and install LM Studio.

Open LM Studio and search for a Vision Model (e.g., qwen2-vl, llava, llama-3-vision).

Download the model that fits your hardware capabilities.

Step 2: Configure the Local Server & Enable CORS (CRITICAL)

For the web browser (MetaGen Pro) to communicate with LM Studio, you must enable CORS.

In LM Studio, go to the Local Server tab (<-> icon).

Load your downloaded Vision Model into the server.

On the right-side panel, look for Server Settings.

Check the box to Enable CORS (Cross-Origin Resource Sharing).

Click Start Server. (By default, it runs on http://localhost:1234/v1).

Step 3: Run MetaGen Pro

Clone this repository or download the source code.

Ensure you have the local dependencies in the same folder (tailwindcss.js, lucide.js, jszip.js, piexif.js). Note: The app will fallback to CDNs if an internet connection is available.

Simply double-click index.html to open it in your modern web browser (Chrome/Edge recommended for File System Access API support).

Step 4: Configure the App

Inside MetaGen Pro, click the Settings (Gear Icon) in the top right corner.

Ensure the LM Studio API URL is correct (usually http://localhost:1234/v1).

(Optional) Enter the exact Model Name if required, otherwise, leave it as default.

Click Save & Close.

💻 How to Use

Auto-Save (Highly Recommended for Large Batches): Click Select Output Folder on the left panel and grant the browser permission. This ensures files are saved to your disk immediately, preventing memory crashes.

Set Rules: Choose your Generation Mode (Metadata vs. Only Prompt). Set your desired Title length, Keyword count, and any words you want to force include/exclude.

Add Images: Drag and drop your JPEG images into the workspace.

Generate: Click Generate Data. Watch as the AI analyzes each image, generates precise metadata, and embeds it directly into the files.

Export: Access your CSV files via the Export CSV button, or check your output folder if Auto-Save is enabled!

🛡️ Privacy & Security

MetaGen Pro is a front-end only application. Your images and data never leave your computer. All communication happens directly between your browser and your local LM Studio instance.

👨‍💻 Developed By

Azizul Haque Shaon
