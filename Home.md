## Installation

Aside from a working LaTeX installation ([TeX Live](http://tug.org/texlive/) recommended), all you need is

 * a working Ruby installation (version 2.3.0 or higher) and
 * a working Gnuplot installation.

The latter is due to a shortcoming in how dependencies are handles (cf. [#65](https://github.com/akerbos/ltx2any/issues/65)). This is going to be fixed at some point in the future.

Then,

 * clone ltx2any to your machine with Git, e.g.
    
   `git clone https://github.com/akerbos/ltx2any.git /your/path/to/ltx2any`

    on UNIX-style shells, and

 * put (a link to) `ltx2any.rb` into the PATH.

### Tips for GNU/Linux

 * You can symlink Bash script `ltx2any` from a folder in your PATH.
 * A convenient way to install Pandoc is with `cabal update; cabal install pandoc`.
   You can keep it up to date using the same command.

### Tips for Windows

 * Install Ruby 2.3.0 (x64) or later by using the [RubyInstaller](http://rubyinstaller.org/).
 * Install [gnuplot](http://www.gnuplot.info/);
   [gp503-win32-mingw.exe](https://sourceforge.net/projects/gnuplot/files/gnuplot/5.0.3/gp503-win32-mingw.exe/download) works.

    During installation, at "Select Additional Tasks", put a checkmark at "Add application directory to your PATH environment variable" (scroll down at the window).
 * [pandoc](http://pandoc.org) works if its available in your PATH environment.
 * Having ruby and gnuplot installed, you can run ltx2any by invoking `ruby <path-to-clone-of-ltx2any>\ltx2any.rb <file>`.

<sub>[Provided by koppor](https://github.com/akerbos/ltx2any/pull/61/files)</sub>

## Integration with editors, viewers and IDEs

There is plenty of tool support for LaTeX and friends; see [here](http://tex.stackexchange.com/questions/339/latex-editors-ides) for an extensive list. You'll find some tips on how to configure some tools to work well with ltx2any or its products below; if you have anything to add, please open a [ticket](https://github.com/akerbos/ltx2any/issues/new)!

### Evince under Apparmor

Evince (and possibly other PDF viewers) may not have permission to open external programs on some platforms like e.g. Ubuntu that use Apparmor; that includes opening TeX files linked in PDF logs created by ltx2any. Find instructions for allowing Evince to start text editors (or any program) [here](http://askubuntu.com/a/693473/69674).

### TeXstudio

 0. Open `Preferences -> Build`.

 1. add a User Command named `ltx2any:ltx2any` with content `/your/path/to/ltx2any/ltx2any -lf raw -synctex %`.

    *Note:* Option `-lf raw` (raw logfile) enables error/warning display of TeXStudio. If you want to use any
    of the processed ltx2any logs, change this accordingly.

 2. Change `Build & View` to `txs:///ltx2any | txs:///view-pdf`. 

![](https://cloud.githubusercontent.com/assets/8226363/12089414/c8c7f884-b2e4-11e5-892b-be781f6f819d.png)

<sub>[Provided by samcarter8](https://github.com/akerbos/ltx2any/issues/75#issuecomment-168663566)</sub>

### SumatraPDF
[Sumatra PDF](http://www.sumatrapdfreader.org/) is a PDF reader for Windows which allows seamless reloading of generated PDFs without the need to reopen them.

To enable opening TeX files via links in `.log.pdf` files, do the following:

1. Download [sumatrapdfrestrict.ini](https://github.com/sumatrapdfreader/sumatrapdf/blob/master/docs/sumatrapdfrestrict.ini).
2. Open the file in a text editor.
3. Replace the last line with `SafeFileTypes = *`.
4. Move the file into `C:\Program Files (x86)\SumatraPDF`.

<sub>[Provided by koppor](https://github.com/akerbos/ltx2any/pull/78)</sub>