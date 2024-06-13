# Using Custom Assets

Most likely, you want to use custom assets instead of the default ones. There are two ways to do this:

## Non-local Version
If you're running WiPersona in a non-local mode (e.g., on the itch.io page), you will need to load your assets each time you use the program for security reasons. WiPersona cannot (and even if it could, wouldn't want to) save information about your files. Nevertheless, the process is quite simple. You just need to use the main menu buttons to load your desired assets.

## Local Version
If you're running WiPersona locally, you can follow the same steps as for the non-local version. Additionally, you can automate the asset replacement process:

- Inside the program's folder, navigate to `data/res/`. There, you will find four files (background.png, scream.png, silence.png, speak.png). You need to replace these files with your custom assets.

The only requirement is that the files retain the same names, including the file extensions. If you use a .jpg file, for example, WiPersona will not recognize it.