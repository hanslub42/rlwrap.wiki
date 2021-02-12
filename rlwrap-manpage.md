# rlwrap(1) - readline wrapper

Fanuary 5, 2021


<a name="synopsis"></a>

# Synopsis

```
rlwrap [rlwrap-options] command \.\.\.
```

<a name="description"></a>

# Description

**rlwrap** runs the specified _command_, intercepting user input
in order to provide **readline**'s line editing, persistent history
and completion. 

**rlwrap** tries (and _almost_ succeeds) to be completely transparent - you
(or your shell) shouldn't notice any difference between **command** and rlwrap
command - except the added readline functionality, of course.
This should even hold true when you are re-directing, piping and
sending signals from and to _command_, and when _command_
manipulates its terminal settings, working directory or (with the **-U** option) command line.

There are many options to add (programmable) completion, handle
multi-line input, colour and re-write prompts. If you don't need
them (and you probably don't), you can skip the rest of this manpage,
although some of those options could make your command line quite a bit more
comfortable...

<a name="options"></a>

# Options


*  -a --always-readline [_password\_prompt_]   
  Always remain in "readline mode", regardless of _command_'s terminal settings.
  If **rlwrap** "does nothing" this is the option to use, as _command_ is apparently already
  doing its own line editing. 
  **NB**: With this
  option, rlwrap will echo (and save) passwords, unless you give _command_'s
  password prompt as an argument.
  .OA -a --always-readline  Password:
  
  The **-N** (**--no-children**) option can be used to avoid wrapping 
  pagers and editors called from _command_; this should make them much more usable
  
*  -A --ansi-colour-aware [_!_]   
  Prompts that use colour, or use other CSI codes to e.g. set window titles or
  enable bracketed-paste will confuse rlwrap, especially at the end of
  long input lines. This option will usually (but by no means always) make rlwrap better behaved in such
  cases.
  
  Giving '!' as an argument will make **rlwrap** remove all color codes
  from the prompt.
  
*   -b --break-chars  _list\_of\_characters_  
  Consider the specified characters word-breaking (whitespace is
  always word-breaking). This determines what is considered a "word",
  both when completing and when building a completion word list from
  files specified by **-f** options following (not preceding!) it.
  Default list (){}[],'+-=&^%$#@";|nbsp;Unless -c is specified, 
  / and \. (period) are included in the default list.
  
*  -c --complete-filenames  
  Complete filenames (filename completion is always case-sensitive,
  even with the -i option). On Linux, OS X, FreeBSD and Solaris
  **rlwrap** will keep track of _command_'s working directory, so
  that relative filenames will be completed as one would expect.
  
*  -C --command-name _command\_name|N_  
  Use _command\_name_ instead of _command_ to determine the names of
  history and completion files, and to initialise readline (as specified in
  ~/.inputrc). A numeric argument N &gt; 0 means: use the Nth argument counting
  backwards from the end of the argument list
  
*  -D --history-no-dupes _n_  
  How aggressively to weed out duplicate entries from the input history.
  If _n_ = **0**, all inputs are kept in the history list, if
  _n_ = **1** (this is the default) consecutive duplicates are dropped
  from the list, while _n_ = **2** will make **rlwrap** drop all
  previous occurrences of the current input from the list.
  
*  -e --extra-char-after-completion _char_  
  By default, rlwrap appends a space after any inserted completion text. Use this 
  option to change this to '' (don't insert anything) or some other character.
  
*  -E --always-echo  
  By default, **rlwrap** avoids displaying passwords by echoing '***' whenever the client
  clears the ECHO flag on its input. This option will make **rlwrap** ignore this ECHO flag
  and always echo the user's input. (**-aPassword:** will still work as expected)
  
  
*  -f --file _file_  
  Split _file_ into words (using the default word-breaking characters, or those specified by --break-chars), and add them to the completion word list. This option can be given more than once, and _adds_ to the default
  completion list in $RLWRAP_HOME or /usr/share/rlwrap/completions.
  
  Specifying **-f .** will make **rlwrap** use the current history file as a
  completion word list.
  
*  -g --forget-matching _regexp_  
  Forget (i.e. never put into the history list) input lines that match 
  the POSIX 1003.2 regular expression _regexp_.
  The match is always case-insensitive. **perl**-style character classes like '\\d' are not recognised, use '[:digit:]'. For more about regular expressions, see **regex (7)**
  
*  -h --help  
  Print a short help message.
  
*  -H --history-filename  _file_  
  Read command history from _file_ (and write it back there if
  --histsize &gt;= 0)  
  
*  -i --case-insensitive  
  Ignore case when completing (filename completion remains case-sensitive). This option has to come before any -f options.
  
*  -I --pass-sigint-as-sigterm  
  Send a TERM signal to _command_ when an INT is received (e.g. when you
  press CTRL-C).
  
*  -l --logfile _file_  
  When in readline mode, append _command_'s output (including echo'ed user input) to
  _file_ (creating _file_ when it doesn't exist).  
  
*  -m --multi-line [_newline\_substitute_]  
  Enable multi-line input using a "newline substitute" character
  sequence (" nbsp;", [space-backslash-space] by default). Newline
  substitutes are translated to newlines before sending the input to
  _command_. With this option, you can call an external editor
  $RLWRAP_EDITOR on the (expanded) current input with the
  _rlwrap\_call\_editor_ key (CTRL-^ by default)
  .OA -m --multi-line ';;'
  
*  -M --multi-line-ext _.ext_  
  Call multi-line-editor on temporary files with filename extension _.ext_ (useful for e.g. automatic syntax colouring)
  
  
*  -n --no-warnings  
  Don't print warnings.
  
*  -N --no-children  
  When **rlwrap** is invoked with the **--always-readline** option, editors and pagers that are called by the client will be pretty unusable, as
  they will see your keypresses only if you press ENTER. **rlwrap -N** will avoid this problem by switching to direct mode if it thinks _command_ is waiting for one of its children. 
   
*  -o --one-shot  
  Send an EOF to _command_ after accepting the first line of input
*  -O --only-cook _regexp_  
  Only ever "cook" prompts that match _regexp_, which can be preceded by  '!', meaning that  **all** matching candidate prompts will be cooked
  immediately ("confident mode").
  
*  -p --prompt-colour [_colour\_name|Colour\_name|colour\_spec_]  
  Use one of the colour names _black, red, green, yellow, blue, cyan, purple (=magenta)_ or _white_, or an ANSI-conformant &lt;colour_spec&gt; to colour any prompt displayed by
  _command_. An uppercase colour name (_Yellow_ or _YELLOW_ ) gives a bold prompt. Prompts that already contain
  (colour) escape sequences or one of the readline "ignore markers" (ASCII 0x01 and 0x02) are not coloured. This option implies --ansi-colour-aware.
  _colour spec_ has the form
  &lt;attr&gt;;&lt;fg&gt;[;&lt;bg&gt;] Example: -p'1;31' will give a bold red prompt on the
  current background (this is the default when no argument is
  given). Google for 'ANSI color' to learn more about colour codes.
  .OA -p --prompt-colour '0;31' 
  
*  -P --pre-given _text_  
  Start **rlwrap** with _text_ in its edit buffer (this will automatically
  set the --always-readline option). 
  
*  -q --quote-characters _list\_of\_characters_  
  Assume that the given characters act as quotes, e.g. when matching
  parentheses. Take care to escape the list properly for your shell (example: -q "\\"'", which happens to be the
  default, or -q "\\"" which will be better for lisp-like input) 
  
*  -r --remember  
  Put all words seen on in- and output on the completion list. 
  
*  -R --renice  
  Make **rlwrap** nicer than _command_ (cf **nice (1)**). This may prevent **rlwrap** from 
  interrupting _command_ to display a prompt when _command_ is still "thinking" about what to output next.
  
*  -s --histsize _N_  
  Limit the history list to N entries, truncating the history file
  (default: 300). A negative size -N (even -0) means the same as N, but treats the history file as read-only.
  
*  -S --substitute-prompt _prompt_  
  Substitute the specified prompt for _command_'s own prompt. Mainly useful when _command_ doesn't have a prompt.
  
*  -t --set-term-name _name_  
  Set _command_'s TERM to _name_. Programs that confuse **rlwrap** with fancy screen control codes can sometimes be tamed by specifying **-t dumb** 
  
*  -U --mirror-arguments  
  (linux only) Keep track of _command_'s arguments as seen by the **ps (1)** command, and mirror them in **rlwrap**'s own arguments
  This can be useful for commands that overwrite command-line password arguments that would be exposed by **rlwrap** without this option. The mirroring takes place
  after the first user input, or every few milliseconds, if you use the --polling\fp option.
  
*  -v --version  
  Print rlwrap version.
  
*  -w --wait-before-prompt _timeout_  
  In order to determine if _command_'s last output is a prompt, **rlwrap** waits _timeout_ milliseconds after receiving it.
  Only when no more output has arrived, it is cooked (coloured, filtered and/or replaced by a substitute prompt) and displayed as a prompt.
  Before this the prompt is displayed "uncooked". Most users won't notice, but heavy cookers can prepend the timeout with a minus sign,
  making rlwrap hold back the prompt until it has been cooked ("patient mode"). This will prevent flashing of the prompt, but it will also interfere with long output lines and make switches from direct to readline mode less reliable. Default timeout: 40 ms 
  
*  -W --polling   
  EXPERIMENTAL: Wake up every _timeout_ millisecs, where _timeout_ is the same as for the -w (--wait-before-prompt) option, 40 ms by default. This is used to sense the slave's interrupt character and ISIG flag and to adjust stdin's terminal settings accordingly, even before you press a key. Try this option e.g. when CTRL-C acts differently on _command_ with, and without, rlwrap. 
  
*  -z --filter _some\_filter_  
  Use _some\_filter_ to change **rlwrap**'s behaviour. Filters can be used to keep certain input out of the history, 
  to change the prompt, to implement simple macros, programmable hotkeys for e.g. fuzzy history search, and programmable completion. **rlwrap** comes with a **perl** and a **python** module
  to make filter writing easy. (cf. **RlwrapFilter(3pm)** for the perl module, the python one is very similar) A number of example filters are installed in the directory /usr/share/rlwrap/filters.
  
      rlwrap -z listing
  
  lists all currently installed filters, while
  
      rlwrap -z some_filter
  
  displays information about _some\_filter_
  
  
  If _some\_filter_ needs arguments, you should quote the whole filter command line: 
    
        rlwrap -z 'some_filter args' command ...
        rlwrap -z 'pipeline filter1 ... : filter2 ... : ...' command ... 
        
  
  If this command line contains shell metacharacters, **rlwrap** passes it to the system shell for parsing. 
  
  As filters have to follow a special protocol, shell commands like **sed** and **grep** cannot be used as **rwlrap** filters. They can, however, be converted into filters by the **makefilter** filter:
  
      rlwrap -z 'makefilter egrep -i --color "error|$"' command
  
  will color all occurrences of "error" (or "Error")  in _command_'s output, while
  
      rlwrap -z 'makefilter --message-type history sed -e s"/whisky/lemonade/"' command
  
  sanitises your drinking history. Both filters can be combined using the **pipeline** filter, of course.
  
  

<a name="examples"></a>

# Examples


* Run **nc** (netcat) with command-line editing and history  
  **rlwrap&nbsp;nc**
* Wrap **smbclient** (which uses readline itself), keep passwords out of the history and don't interfere with pagers (like **less**) called by smbclient.  
  **rlwrap&nbsp;-aPassword:&nbsp;-N&nbsp;smbclient //PEANUT/C**
* Wrap _sensitive\_app_, hide password from **ps** (if _sensitive\_app_ does so) and keep all input that starts with a space out of history:  
  **rlwrap -g '^ ' -U sensitive_app --password MySeCrEt**
* Wrap **gauche** (a Scheme interpreter) with a bold blue prompt, enable multi-line editing (using .scm as filename extension) and don't consider single quotes as quotes (so that the parentheses in e.g. (print 'q) match)    
  **rlwrap&nbsp;-pBlue -m&nbsp;-M&nbsp;.scm&nbsp;-q'"' gosh**
* Wrap **sqlite3**, use the **pipeto** filter to be able to pipe the output of SQL commands through **grep** and/or **less**, complete (case-insensitively) on the SQL keywords in 'sql_words'  
  **rlwrap&nbsp;-a&nbsp;-z&nbsp;pipeto&nbsp;-i&nbsp;-f&nbsp;sql_words&nbsp;sqlite3&nbsp;contacts.db**
* In a shell script, use **rlwrap** in 'one-shot' mode as a replacement for **read**  
  **order=$(rlwrap&nbsp;-pYellow&nbsp;-S&nbsp;'Your pizza?&nbsp;'&nbsp;-H past_orders&nbsp;-P&nbsp;Margherita&nbsp;-o&nbsp;cat)**
  

<a name="direct-mode-and-readline-mode"></a>

# Direct Mode and Readline Mode

Most simple console commands put your terminal either in "cooked" or
in "raw" mode. In cooked mode the terminal will wait until you press
the ENTER key before handing the entire line to the program, in raw
mode every key you press is handed down immediately. In cooked mode
you generally can use the backspace key, but not the arrow keys, to
edit your input. Most simple console commands use cooked mode whenever
they want whole input lines, and raw mode when they want single
keypresses. More sophisticated commands tend to use raw mode all the
time; they may sometimes be rlwrappable with the **-a** (and **-N**) options.

When you **rlwrap** _command_, **rlwrap** will run it a
in a separate session, under its own (controlling) "pseudo-terminal" (pty),
and monitor this pty to see whether it is in raw, or in
cooked mode. In the first case, **rlwrap** will copy all input
and output directly between _command_ and your terminal ("direct
mode"). In the second case, **rlwrap** will use readline to edit your input ("readline mode"), and monitor 
**command**'s output - every last line that doesn't end with a newline is a potential prompt. How it handles such a candidate prompt depends on its being in "patient" or "impatient" mode:



<a name="patient-impatient-and-confident-mode"></a>

# Patient, Impatient and Confident Mode

If _command_ writes a lot of output, it tends to be written (and
read) in "chunks". Not all chunks will end with a newline, and we need
to distinguish their last lines ("candidate prompts") from real prompts, especially if we
want to re-write ("cook") prompts. **rlwrap** solves this (almost)
by waiting a little, to see if there is more to come. "A little" is 40
msec by default, but this can be changed with the **-w** option.
Normally **rlwrap** writes the candidate prompt as soon as it is
received, replacing it with a "cooked" version after the wait
time. This is called "impatient" mode. If you don't like the flashing
effect (which can become annoying when you "cook" the prompt heavily) you
can put **rlwrap** in "patient mode" by specifying a negative value with **-w** (e.g. -w -40). Rlwrap 
will then hold back the prompt and only print if after cooking.
If prompts always match some regular expression you can specify "confident mode" with **--only-cook='!&lt;regexp&gt;'** (note the exclamation mark).
Then all candidate prompts that match (and only those) will be cooked immediately. They will, however, not be "uncooked" if more output arrives, which can happen
if they weren't prompts after all. Confident mode doesn't work  with a negative value for the **-w** option.


<a name="cooking-prompts"></a>

# Cooking Prompts

If and when **rlwrap** decides that it has a prompt, it will
perform a number of actions on it, depending on the given options:
filtering (**-z**), substituting (**-S**) and colouring
(**-p**), in this order. The resulting "cooked" prompt is then
printed (after erasing the "raw" prompt, if necessary)

<a name="special-keys-and-bindable-commands"></a>

# Special Keys and Bindable Commands


* **Control + O**  
  Accept the current line, but don't put it in the history list. This action
  has a **readline** command name _rlwrap-accept-line-and-forget_
* **Control + ^**  
  Use an external editor (see RLWRAP_EDITOR below) to edit the current input (this will only work if the -m
  option is set). This action has a **readline** command name _rlwrap-call-editor_
* **(Not currently bound)**  
  Any key (or key sequence, see below) can be bound to the **readline** command _rlwrap-direct-keypress_. This key (or keys) will then always
  be sent directly to _command_, even when **rlwrap** is not in direct mode. 
* **(Not currently bound)**  
  Any key or key combination can be bound to the **readline** command _rlwrap-direct-prefix_. This makes it possible to
  define multi-key direct keypresses by defining their first key(s) as a 'direct prefix'
* **(Not currently bound)**  
  Any key can be bound to the **readline** command _rlwrap-hotkey_. This key will then cause the current
  input line and the current history to be filtered (cf. **RlwrapFilter(3pm)**) through the current filter (hence be a no-op when there is no filter), which then can re-write the input line, move the cursor and update the history. After that, the user can still edit the resulting input.
* **(Not currently bound)**  
  _rlwrap-hotkey-without-history_ acts like _rlwrap-hotkey_, but the history (which can be quite large) is not passed to the filter. This is more efficient if the filter wouldn't do anything useful with the history anyway.

The special keys were chosen for no other reason than that they are not currently bound to any
readline action. If you don't like them, (or your window manager swallows them) they (and the other 4 commands)
can be re-bound more sensibly by including lines like the
following in your **~/.inputrc**:

       "eM-e C-m" : rlwrap-accept-line-and-forget         # ESC-ENTER to accept but keep out of history
       "eC-x"    : rlwrap-call-editor                    # CTRL-x e to edit (multi-line) input in editor of your choice 
        $if erl                                          # (only) for the Erlang shell:
           "eC-g": rlwrap-direct-keypress                # pass CTRL-g directly to enter 'user switch' command
        $endif 
        "eC-t"   : rlwrap-direct-prefix                  # make it possible to define direct keypresses that start with CTRL-t ...
        "eC-tx"  : rlwrap-direct-keypress                # ... in that case: pass CTRL-t + x directly.
        "eC-y"   : rlwrap-hotkey-without-history         # CTRL-y to filter input line (and e.g. insert X selection)

cf. the **readline(3)** manpage. (NB: take care to not use keys that are already caught by your window manager, or by the terminal driver, like CTRL+S, as **rlwrap** will never see those)

<a name="environment-"></a>

# Environment 


* **RLWRAP\_HOME**:   
  directory in which the history and completion files are kept.
* **RLWRAP\_EDITOR** (or else **EDITOR**, or else **VISUAL**):   
  editor to use for multi-line input (and rlwrap-edit-history). Example:

        export RLWRAP_EDITOR="vi&nbsp;+%L"
        export RLWRAP_EDITOR="vim&nbsp;'+call&nbsp;cursor(%L,%C)'"
        export RLWRAP_EDITOR="emacs +%L:%C %F"

The first example above is the default; %L and %C are replaced by
line and column numbers corresponding to the cursor position in
**rlwrap**'s edit buffer, %F is replaced by name of the (temporary) file.
If %F is not used, this name is put after the (expanded) $RLWAP_EDITOR  

* **RLWRAP\_FILTERDIR**:   
  Any executable along your PATH can in theory
  be used as a filter, but because filters have to follow a rather outlandish
  protocol (cf. **RlwrapFilter (3)**) it is a good idea to keep them
  separate. This is why **rlwrap** adds a special filter directory in front of $PATH just before launching a filter. By default, this is 
  /usr/share/rlwrap/filters, but $RLWRAP_FILTERDIR is used instead, if set.

<a name="signals"></a>

# Signals


A number of signals are forwarded to _command_:
HUP INT QUIT USR1 USR2 TERM and (by way of resizing 
_command_'s terminal) WINCH. Some care is taken to handle
TSTP (usually a result of a CTRL-Z from the terminal) sensibly - for example, after suspending **rlwrap** in the middle of a line edit, continuing (by typing 'fg') will land you at the exact spot where you suspended it.

A filter can be used to modify/ignore signals, or send output "out of band" to the rlwrapped command.

Filters (except those that filter signals) that take more than 1 second to respond can be
interrupted by a CTRL-C from the terminal (although **rlwrap** will not survive this) 

If _command_ changes the keystrokes that send a particular signal
from the keyboard (like emacs, which uses CTRL-G instead of CTRL-C)
**rlwrap** will do the same (but only after the next keystroke - use the 
**--polling** option to make rlwrap more transparent in this respect)

When _command_ is killed by a signal, **rlwrap** will clean up,
reset its signal handlers an then commit suicide by sending the same
signal to itself.  This means that your shell sees the same exit status as it 
would have seen without **rlwrap**. 


<a name="redirection"></a>

# Redirection

When the standard input is not a terminal (or when run inside an emacs
buffer), editing input doesn't make sense, so **rlwrap**
will ignore all options and simply execute _command_ in place of
itself. When stdout (or stderr) is not a terminal, rlwrap will
re-open it to /dev/tty (the users terminal) after it has started
_command_, so that _command_'s output is redirected as
expected, but keyboard input and **rlwrap** error messages are still
visible.

The upshot of this is that **rlwrap** _command_ behaves more or
less like _command_ when redirecting. 


<a name="exit-status"></a>

# Exit Status

non-zero after a **rlwrap** error, or else _command_'s exit
status. **rlwrap** will always leave the terminal in a tidy state,
even after a crash. 

<a name="files"></a>

# Files

**rlwrap** expects its history and completion files in $RLWRAP_HOME, but uses .dotfiles in the user's
home directory if this variable is not set. This will quickly become messy if you use **rlwrap** for many different commands. 

* $RLWRAP\_HOME/_command__history, ~/._command__history  
  History for _command_ (remember that _command_ may be overridden by the **--command-name** (or **-C**) option)  
* $RLWRAP\_HOME/_command__completions, ~/._command__completions  
  Per-user completion word list for _command_. **rlwrap** never
  writes into this list, but one can use **-l** _logfile_  and then **-f** _logfile_ to
  simulate the effect of a **-r** option that works across
  invocations.
* /usr/share/rlwrap/completions/_command_    
  System-wide completion word list for _command_. This file is only
  consulted if the per-user completion word list is not found.
* $INPUTRC, ~/.inputrc  
  Individual **readline** initialisation file (See **readline** (3) for
  its format). **rlwrap** sets its _application name_ to
  _command_ (this can be overridden by the **-C** option), enabling different behaviours for different commands.
  One could e.g. put the following lines in **~/.inputrc**:  
    .if t .ft CW
    
       $if coqtop
           set show-all-if-ambiguous On
       $endif
    
    .if t .ft P
      making **rlwrap** show all completions whenever it runs **coqtop**

<a name="bugs-and-limitations-"></a>

# Bugs and Limitations 

Though it is flexible, delivers the goods (readline functionality), and adheres to the Unix
"many small tools" paradigm, **rlwrap** is a kludge. It doesn'tknow anything about
_command_'s internal state, which makes context-sensitive completion
impossible. Using the GNU Readline library from within _command_ is
still by far the best option.

Also, as "it takes two to tango" there is no way for **rlwrap**
to synchronise its internal state with _command_, resulting in a
number of subtle race conditions, where e.g. _command_ may have
changed the state of its terminal before **rlwrap** has read
_command_ output that was written before the state change. You
will notice these races especially on a busy machine and with heavy
"cooking" and filtering, when suddenly (and unpredictably) prompts or
command output are garbled or incorrectly coloured.
 
**rlwrap** can try, but often fails to, handle prompts that contain
control characters (prompts, and the effect of **-A** and **-t**, can be analysed by
the filter **dissect\_prompt**). If  **-A**
(**--ansi-colour-aware**) doesn't help, a
filter may be needed to clean up the prompt.  Specifying
**--set-term-name** with a simpler, of even dumb, terminal may also
help.





<a name="version"></a>

# Version

This manpage documents rlwrap version 0.45

<a name="authors"></a>

# Authors


The GNU Readline library (written by Brian Fox and Chet Ramey) does
all the hard work behind the scenes, the pty-handling code (written by
Geoff C. Wing) was taken practically unchanged from **rxvt**, and
completion word lists are managed by Damian Ivereigh's **libredblack**
library. The rest was written by Hans Lub ([hanslub42@gmail.com](mailto:hanslub42@gmail.com)).

<a name="see-also"></a>

# See Also



* **readline(3), RlwrapFilter(3pm)**  
  
  
  
  
