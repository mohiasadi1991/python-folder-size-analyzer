import os
import json
from pathlib import Path

def format_size(size):
    units = ["B", "KB", "MB", "GB", "TB"]

    for unit in units:
        if size < 1024:
            return f"{size:.2f} {unit}"
        size /= 1024

    return f"{size:.2f} PB"

def analyze_folder(folder_path):
    root = Path(folder_path).expanduser()

    if not root.exists() or not root.is_dir():
        print("Invalid folder path.")
        return None

    total_size = 0
    file_count = 0
    folder_count = 0
    files = []
    errors = 0

    for current_root, directories, filenames in os.walk(
        root, onerror=lambda error: None
    ):
        folder_count += len(directories)

        for filename in filenames:
            file_path = Path(current_root) / filename

            try:
                if file_path.is_symlink():
                    continue

                size = file_path.stat().st_size
                total_size += size
                file_count += 1

                files.append({
                    "name": filename,
                    "path": str(file_path),
                    "size": size
                })

            except OSError:
                errors += 1

    files.sort(key=lambda item: item["size"], reverse=True)

    return {
        "folder": str(root.resolve()),
        "total_size": total_size,
        "file_count": file_count,
        "folder_count": folder_count,
        "largest_files": files[:10],
        "errors": errors
    }

def display_report(report):
    print("\n====== FOLDER SIZE REPORT ======")
    print(f"Folder: {report['folder']}")
    print(f"Total size: {format_size(report['total_size'])}")
    print(f"Files: {report['file_count']}")
    print(f"Subfolders: {report['folder_count']}")
    print(f"Files skipped due to errors: {report['errors']}")

    print("\n--- 10 Largest Files ---")

    if not report["largest_files"]:
        print("No files found.")
    else:
        for index, file in enumerate(
            report["largest_files"], start=1
        ):
            print(
                f"{index}. {file['name']} - "
                f"{format_size(file['size'])}"
            )

def save_report(report):
    output = {
        "folder": report["folder"],
        "total_size": report["total_size"],
        "total_size_readable": format_size(
            report["total_size"]
        ),
        "file_count": report["file_count"],
        "folder_count": report["folder_count"],
        "largest_files": report["largest_files"],
        "errors": report["errors"]
    }

    try:
        with open(
            "folder_report.json", "w", encoding="utf-8"
        ) as file:
            json.dump(output, file, indent=4, ensure_ascii=False)

        print("\nReport saved to folder_report.json")

    except OSError as error:
        print(f"Could not save report: {error}")

def main():
    print("=== Python Folder Size Analyzer ===")
    folder = input("Enter folder path: ").strip()

    if not folder:
        print("Folder path cannot be empty.")
        return

    report = analyze_folder(folder)

    if report is None:
        return

    display_report(report)

    choice = input(
        "\nSave report as JSON? (y/n): "
    ).strip().lower()

    if choice == "y":
        save_report(report)

    print("\nAnalysis completed!")

if __name__ == "__main__":
    main()
