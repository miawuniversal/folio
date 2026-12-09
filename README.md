# archlib

Your architecture references, researched by Claude and laid out as a 3D library you can walk through. A Windows desktop app; the library works offline. Made by the MIAWS research group.

Point it at your folders, a Miro board or a web page. archlib groups your images by project; Claude finds the architect, year, place, plans and sections of each work; everything lands in one library tagged by typology, material and scale.

## Install

Download **archlib-setup.exe** from the [latest release](https://github.com/miawuniversal/archlib/releases/latest) and run it. Windows 10 and 11, 64-bit, no admin rights needed.

The installer is not code-signed yet, so Windows may say it doesn't know the publisher: click **More info**, then **Run anyway**.

## Research with Claude

1. Install [Claude Desktop](https://claude.ai/download) and sign in.
2. Open archlib, press **Create a library**, then in **03 Research** press **Connect to Claude**. If Claude is open, archlib asks you to quit it first and press the button again; then it does the setup and opens Claude.
3. Press **Research with Claude** and send the message that opens in Claude. Claude picks up that library, proposes a project list from your files if you have none, and researches it batch by batch.

Or, in **Settings**, add an Anthropic API key and archlib researches on its own (billed by Anthropic per use; it shows an estimate first).

## Privacy

Your files stay on your computer, in the `archlib` folder of your user account. Nothing is uploaded to MIAWS. Claude never receives your images or documents: it gets project names and the clues archlib reads from your files (folder and file names, PDF titles, captions and titles of web pages, Miro card text, photo metadata) and searches the web for them.

Uninstalling keeps your libraries, and an API key saved in Settings until you remove it there. If you connected Claude Desktop, remove archlib from Claude's Developer settings too.

Images found online belong to their authors: archlib stores the credit and source of each one, and the library is for your own study.

More: [miaws.com/repository](https://miaws.com/repository/)
