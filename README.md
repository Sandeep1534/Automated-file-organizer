# Automated-file-organizer
Develop a Python script that scans a specified directory, identifies files by their  extensions (e.g., .py, .txt, .jpg), and automatically organizes them into categorized  folders (e.g., "Documents", "Images", "Code"). The script should handle edge cases like  duplicate filenames and permission errors while logging all operations.
import os
import shutil
import logging

# --- Setup logging ---
logging.basicConfig(
    filename="file_organizer.log",
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(message)s"
)

# --- Define categories ---
CATEGORIES = {
    "Documents": [".txt", ".pdf", ".docx", ".xlsx", ".pptx"],
    "Images": [".jpg", ".jpeg", ".png", ".gif"],
    "Code": [".py", ".java", ".cpp", ".js", ".html", ".css"],
    "Archives": [".zip", ".rar", ".tar", ".gz"],
    "Audio": [".mp3", ".wav"],
    "Video": [".mp4", ".mkv", ".mov"]
}

def organize_files(folder_path):
    if not os.path.exists(folder_path):
        logging.error(f"Folder does not exist: {folder_path}")
        print("❌ Folder not found!")
        return

    # Loop through files
    for filename in os.listdir(folder_path):
        file_path = os.path.join(folder_path, filename)

        # Skip if it's a folder
        if os.path.isdir(file_path):
            continue

        # Find file extension
        _, ext = os.path.splitext(filename)
        ext = ext.lower()

        # Find matching category
        category = None
        for cat, extensions in CATEGORIES.items():
            if ext in extensions:
                category = cat
                break
        if category is None:
            category = "Others"

        # Create category folder if not exists
        category_folder = os.path.join(folder_path, category)
        os.makedirs(category_folder, exist_ok=True)

        # Handle duplicate filenames
        new_path = os.path.join(category_folder, filename)
        counter = 1
        while os.path.exists(new_path):
            name, ext = os.path.splitext(filename)
            new_filename = f"{name}_{counter}{ext}"
            new_path = os.path.join(category_folder, new_filename)
            counter += 1

        try:
            shutil.move(file_path, new_path)
            logging.info(f"Moved: {filename} → {category}/")
        except PermissionError:
            logging.error(f"Permission denied: {filename}")
        except Exception as e:
            logging.error(f"Error moving {filename}: {e}")

    print("✅ Files organized successfully!")


# --- Run the script ---
if __name__ == "__main__":
    folder = input("Enter the folder path to organize: ").strip()
    organize_files(folder)
