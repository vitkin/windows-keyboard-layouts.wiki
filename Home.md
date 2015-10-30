## Importation of the project usialtgr

Importation of the Google Code project [usialtgr](https://code.google.com/p/usialtgr/):
*USA International (AltGr dead keys) on Windows*

### Description

Are you tired of tapping the space bar every time you hit the ' key? Compare before and after:

| Before = US International | After = AltGr dead keys | Result |
|---------------------------|-------------------------|--------|
| ', space                  | '                       | '      |
| shift+', space            | shift+'                 | "      |
| ', e                      | AltGr+', e              | é      |
| shift+6, a                | AltGr+Shift+6, a        | â      |
| etc.                      | etc.                    | etc.   |

AltGr is simply the **right Alt key** on your keyboard. As you see, typing quotation marks becomes faster and typing accents (acute, umlaut, etc.) becomes slower. What do you do more often?

Steps to install this keyboard layout:

1. If you have installed this keyboard layout before, then first [follow the uninstall instructions](./uninstall).
2. [Download](http://code.google.com/p/usialtgr/downloads/list) the layout.
3. Extract the Zip file.
Run the installer (please be patient, it takes a minute to complete).
4. Follow [these steps](http://windows.microsoft.com/en-US/windows7/Change-your-keyboard-layout) to change the keyboard layout to `United States-International (AltGr dead keys)`. 

---
Works on Windows XP, Windows Vista, Windows 7 and Windows 8. 

### How the branch usialtgr has been imported

1. Create the directory:

    ```bash
    mkdir usialtgr
    ```

2. Change to that directory:

    ```bash
    cd usialtgr
    ```

3. Initialize the Subversion import:

    ```bash
    git svn init \
    -s \
    --no-metadata \
    --prefix="svn/" \
    http://usialtgr.googlecode.com/svn
    ```

4. Set the location of the authors mapping file:

    ```bash
    git config svn.authorsfile .git/authors
    ```

5. Create the authors mapping file:

    ```bash
    cat > .git/authors << EOF
    m.miermans@gmail.com = Matt Miermans <m.miermans@gmail.com>
    m.miermans = Matt Miermans <m.miermans@gmail.com>
    (no author) = Matt Miermans <m.miermans@gmail.com>
    EOF
    ```

6. Import the Subversion commits:

    ```bash
    git svn fetch
    ```

7. Rename the master branch:

    ```bash
    git branch -m usialtgr
    ```

8. Filter the branch to convert the keyboard layout file from UTF-16LE to UTF-8:

    ```bash
    git filter-branch --tree-filter '
    iconv -f utf-16 -t utf-8 "United States-International (AltGr dead keys).klc" > kbdusiag.klc
    mv kbdusiag.klc "United States-International (AltGr dead keys).klc"
    '
    ```

### How the wiki has been imported

1. Create the directory:

    ```bash
    mkdir usialtgr.wiki
    ```

2. Change to that directory:

    ```bash
    cd usialtgr.wiki/
    ```

3. Initialize the Subversion import:

    ```bash
    git svn init \
    --trunk="wiki" \
    --no-metadata \
    --prefix="svn/" \
    http://usialtgr.googlecode.com/svn
    ```

4. Set the location of the authors mapping file:

    ```bash
    git config svn.authorsfile .git/authors
    ```

5. Create the authors mapping file:

    ```bash
    cat > .git/authors << EOF
    m.miermans@gmail.com = Matt Miermans <m.miermans@gmail.com>
    m.miermans = Matt Miermans <m.miermans@gmail.com>
    (no author) = Matt Miermans <m.miermans@gmail.com>
    EOF
    ```

6. Import the Subversion commits:

    ```bash
    git svn fetch
    ```
