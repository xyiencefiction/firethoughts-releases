# Privacy

Your notes stay on your Mac. There is no account and no analytics: I never see
what you write or how you use Firethoughts.

This page says what the app reads, what it sends, and to whom. Applies to
version 0.10 and later.

## On your Mac

Your Sparks, images, stickers and tapes are plain files in Firethoughts' own
folder:

    ~/Library/Containers/com.lexyfilbert.Firethoughts/Data/Library/Application Support/Firethoughts

## What goes online automatically

- **Link cards:** Firethoughts asks the linked website for its title and image.
- **Updates:** about once a day, Firethoughts asks GitHub for a new version. You
  choose when to install it.

Everything below is off until you set it up or turn it on.

## Chat

- Chat sends your messages, the files you attach and what you share with it to
  the AI you chose. You can share Sparks, a page or a folder. They go straight
  to that AI, and its own privacy rules apply.
- When you attach a file, only its text or a small preview is sent. For photos in
  a folder, only small copies are sent.
- An AI you share a Spark with also reads the title and time of the events and
  reminders linked in it.
- Claude Code and Codex run on your Mac with your own login, and send what they
  read to Anthropic or OpenAI. They can read files on your Mac and search the
  web. They ask before they change a file, unless you let them act without
  asking.
- With Ollama or LM Studio, chat goes to that app on your Mac. Some of Ollama's
  models run online; the chat tells you before it uses one.
- Chats are forgotten when you quit. The AI's company may keep its own copy.
- API keys stay in your Mac's Keychain. Each is sent only to its own service.

## Other AI apps on your Mac

- Claude, Claude Code and other AI apps can read your Sparks only while **Let AI
  apps read your Sparks** is on in **Settings › Connections**. A second switch
  lets them change your Sparks.
- Anything those apps read goes to the company behind them.

## Calendar and Reminders

- They are read only while they are on in **Settings › Connections**, and never
  sent anywhere. An event or reminder you link is part of your Spark, so an AI
  you share that Spark with reads its title and time.
- Your calendar is never changed.
- Reminders are changed only while **Make and check off reminders** is on.
  Firethoughts only creates reminders you ask for (or type as a dated task), and
  checks off linked ones when you do. It never deletes reminders.
- A place you type, in a task or in Settings, is looked up with Apple Maps. Only
  the place name or address you typed goes to Apple.

## Apple Notes

- Firethoughts reads the names, folders and dates of your notes, never what is in
  them.
- None of this is sent anywhere. A note you link is part of your Spark, so an AI
  you share that Spark with reads its name.

## Figma

- Firethoughts asks Figma for the names, folders and dates of the files in the
  teams you add, and for a file's thumbnail when you open its card. It never
  reads anything else in a file.
- Only your access token and the IDs of the teams you added and their folders go
  to Figma. The token stays in your Mac's Keychain.

## Notion

- When you type "@", the words after it go to Notion to find pages by title. Only
  pages you shared with your connection are found.
- When you open a page's card, Firethoughts asks Notion for its title, icon, last
  edited date, and location. It never reads what is on a page.
- Only your access token, the words after "@", and page and database IDs go to
  Notion. The token stays in your Mac's Keychain.

## Double-tap to open

Opening Firethoughts with a double tap on Option (⌥) or Control (⌃) needs
**Input Monitoring** in System Settings. Other keys only tell it that the double
tap was interrupted. What you type is never kept or sent.
