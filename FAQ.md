### What is Vita3K and where can I get it?
Vita3K is an open-source experimental Sony PlayStation Vita emulator for Windows, Linux and Mac OS written in C++. It is currently capable of booting and playing homebrew games (see [Homebrew Compatibility List](https://github.com/Vita3K/homebrew-compatibility).
The source code for Vita3K is hosted here on [GitHub](https://github.com/Vita3K/Vita3K/). You may grab the latest compiled revisions for Windows from [AppVeyor](https://ci.appveyor.com/project/Vita3K/vita3k/branch/master/artifacts) and Mac OS from [Travis](https://travis-ci.org/Vita3K/Vita3K/builds).

---

### What are the system requirements I need to run it?
The requirements for running Vita3K are still not fully known and may change a lot during its current development stage. The absolute **minimum requirements** for running the program are:
* **CPU:** An x64 CPU;
* **GPU:** An OpenGL 4.1 capable graphics card.
* **OS:** Windows 7/8/10, Linux, BSD (Must be a 64-bits OS).

Windows only software requirements:
* [Visual C++ Redistributable Packages for Visual Studio 2015](http://www.microsoft.com/en-us/download/details.aspx?id=48145);
* [DirectX End-User Runtime Web Installer](https://www.microsoft.com/en-us/download/details.aspx?id=35).

---

### Does Vita3K support commercial games?
**Some**. The emulator is in an early stage of development and a lot of features required to run many commercial games haven't been implemented yet. Currently, many games made with GameMaker Engine works flawlessly.

More games will be supported when the hardware/firmware emulation is accurate enough to run them. It all depends on the amount of developers working on this project, their skills, and free time, etc. Ignore any estimates and guesses you find out there.

---

### Can I play multiplayer games online with real consoles or other Vita3K users?
Playing commercial games online with real PlayStation Vita systems would require the user to connect to PlayStation Network which isn't very feasible due to obvious technical and legal limitations.

That said, networking is partly implemented and you can play some **homebrew** multiplayer games like [vitaQuake](https://github.com/Rinnegatamante/vitaQuake) just fine.

---

### I'd like to create a patch, contribute, or possibly become a developer. Where do I start?
That's awesome, contributions are welcome! Check the [Coding Style Guidelines](https://github.com/Vita3K/Vita3K/wiki/Coding-Style), and [Developer Information](https://github.com/Vita3K/Vita3K/wiki/Developer-Information).

Most dev discussion happens on Discord, so be sure to hit us up on our [Discord Server](https://discord.gg/n8HV3dN) in the **#development** channel.


Find something you want to implement or improve (such as broken games, bugs, missing features, [Roadmap](https://github.com/Vita3K/Vita3K/wiki/Roadmap) goals, etc.), work on it, test your changes and send a [Pull Request](https://help.github.com/articles/using-pull-requests).

---

### There is some issue/feedback/comment that I want to report.
Good, you can do it through the [GitHub Issue Tracker](https://github.com/Vita3K/Vita3K/issues)
Please follow this guidelines before sending anything:
- Check if your system matches all the system minimum requirements;
- Check if the issue is meaningful for the team (e.g. "Persona 4 Golden doesn't work" is obvious and therefore useless);
- Search older issues/forum threads to see if your issue was already submitted;
- Use understandable English. It doesn't need to be perfect, but clear enough to understand your message;
- While reporting issues, don't forget to include details about your system (OS, CPU, GPU, etc.), as well as the Vita3K.log file.
