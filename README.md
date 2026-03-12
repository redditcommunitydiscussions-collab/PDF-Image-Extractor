# PDF Image Extractor & Page Renderer for Google Colab
 
This  notebook provides a versatile tool for extracting images from PDF documents and rendering PDF pages as high-resolution PNG images. It's designed for ease of use within the Colab environment, supporting direct file uploads and integration with Google Drive.

**Features**
Extract Embedded Images: Automatically finds and saves all embedded raster images (like photos, diagrams) from each page of a PDF.
Render PDF Pages: Converts every page of a PDF into a high-resolution PNG image, capturing all visual content, including text, graphics, and layout.
Flexible Input Options: Choose to upload a PDF file directly from your local machine or specify a PDF located in your Google Drive.
Automatic Downloads: Provides direct download links for all extracted or rendered images, making it easy to retrieve your files.
User-Friendly Interface: Interactive prompts guide you through the process step-by-step.

**Installation**
This notebook handles its own dependencies. Simply run the first code cell, and it will automatically install PyMuPDF (fitz) and prepare the environment.

**Usage**
Run the first code cell in the notebook. This sets up the environment and displays the main menu.
Select an Option:
1. Upload a PDF file (and extract embedded images)
2. Specify a PDF file from Google Drive (and extract embedded images)
3. Upload a PDF file (and render all pages as images)
4. Specify a PDF file from Google Drive (and render all pages as images)
Follow Prompts:
If uploading, a file browser will appear for you to select your PDF.
If using Google Drive, you will be prompted to mount your Drive and then enter the full filename of your PDF (e.g., My Document.pdf). The script will search your entire 'My Drive' for the file.
Processing: The notebook will process the PDF based on your selection.
Download Images: Once processing is complete, you will see a list of generated image files, each with a direct download link. The files will also be saved in an extracted_images folder within your Colab environment.

**Output**
All generated images will be saved in a directory named extracted_images in your Colab runtime. For convenience, the script will also provide individual download links for each generated image.
