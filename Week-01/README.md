# Week 01 — Weekly Task

## Requirements Completed
- Created the ROS 2 workspace structure.
- Created README.md and setup_notes.txt.
- Displayed and saved the workspace structure.
- Captured and uploaded the terminal screenshot.

## Commands Used

- `sudo apt install tree` — Installed the tree command.
- `cd ~` — Navigated to the home directory.
- `mkdir ros2_workspace` — Created the workspace.
- `cd ros2_workspace` — Entered the workspace.
- `mkdir src logs config` — Created three directories.
- `ls` — Listed directory contents.
- `nano README.md` — Created and edited the README file.
- `nano config/setup.notes.txt` — Created the configuration file.
- `mv config/setup.notes.txt config/setup_notes.txt` — Corrected the filename.
- `tree ~/ros2_workspace` — Displayed the workspace structure.
- `tree ~/ros2_workspace > ~/workspace_structure.txt` — Saved the output.
- `cat ~/workspace_structure.txt` — Displayed the saved output.
- `mkdir -p ~/screenshots` — Created the screenshots folder.
- `cp ~/Pictures/Screenshots/tree-output.png ~/screenshots/` — Copied the screenshot.

## Deliverable 1 — Workspace Structure

```text
/home/laith0-0/ros2_workspace
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src

4 directories, 2 files
```

[workspace_structure.txt](workspace_structure.txt)

## Deliverable 2 — README.md

```text
# ROS 2 Workspace
This workspace is prepared for ROS 2 development.
- Ubuntu 24.04 LTS
- ROS 2 Jazzy Jalisco
```

## Deliverable 3 — setup_notes.txt

```text
Configuration files will be placed here.
```

## Deliverable 4 — Screenshot

![tree output](screenshots/tree-output.png)

## Self-Validation Checklist

- [x] Workspace contains src, logs and config.
- [x] README.md and config/setup_notes.txt exist.
- [x] README.md contains the four required lines exactly.
- [ ] setup_notes.txt contains the required text exactly.
- [x] workspace_structure.txt matches the tree output.
- [x] Screenshot shows the tree command and its output.
- [ ] Repository is public and correctly named.
- [x] Root README contains my name, course title, description and Week-01 link.
- [ ] All files and the screenshot are accessible in a private browser window.
- [ ] No passwords, tokens or sensitive information are included.
- [ ] Week-01 link submitted through Google Classroom.
