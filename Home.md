# Em
# System wide functions and aliases
# Environment stuff goes in /etc/profile

export PS1='\[\033[01;32m\]\u:\[\033[01;36m\]\h\[\033[01;34m\] \w\[\033[35m\]:\[\033[01;36m\]>\[\033[00m\] '

# enable color support of ls and also add handy aliases
if [ -x /usr/bin/dircolors ]; then
    test -r ~/.dircolors && eval "$(dircolors -b ~/.dircolors)" || eval "$(dircolors -b)"
    alias ls='ls --color=auto'

    alias grep='grep --color=auto'
    alias fgrep='fgrep --color=auto'
    alias egrep='egrep --color=auto'
fi

# are we an interactive shell?
if [ "$PS1" ]; then
  if [ -z "$PROMPT_COMMAND" ]; then
    case $TERM in
    xterm*|vte*)
      if [ -e /etc/sysconfig/bash-prompt-xterm ]; then
          PROMPT_COMMAND=/etc/sysconfig/bash-prompt-xterm
      elif [ "${VTE_VERSION:-0}" -ge 3405 ]; then
          PROMPT_COMMAND="__vte_prompt_command"
      else
          PROMPT_COMMAND='printf "\033]0;%s@%s:%s\007" "${USER}" "${HOSTNAME%%.*}" "${PWD/#$HOME/~}"'
      fi
      ;;
    screen*)
      if [ -e /etc/sysconfig/bash-prompt-screen ]; then
          PROMPT_COMMAND=/etc/sysconfig/bash-prompt-screen
      else
          PROMPT_COMMAND='printf "\033k%s@%s:%s\033\\" "${USER}" "${HOSTNAME%%.*}" "${PWD/#$HOME/~}"'
      fi
      ;;
    *)
      [ -e /etc/sysconfig/bash-prompt-default ] && PROMPT_COMMAND=/etc/sysconfig/bash-prompt-default
      ;;
    esac
  fi

  # Turn on parallel history
  shopt -s histappend
  history -a
  # Turn on checkwinsize
  shopt -s checkwinsize
  [ "$PS1" = "\\s-\\v\\\$ " ] && PS1="[\u@\h \W]\\$ "

  # You might want to have e.g. tty in prompt (e.g. more virtual machines)
  # and console windows
  # If you want to do so, just add e.g.
  # if [ "$PS1" ]; then
  #   PS1="[\u@\h:\l \W]\\$ "
  # fi
  # to your custom modification shell script in /etc/profile.d/ directory
fi

if ! shopt -q login_shell ; then # We're not a login shell
    # Need to redefine pathmunge, it get's undefined at the end of /etc/profile
    pathmunge () {
        case ":${PATH}:" in
            *:"$1":*)
                ;;
            *)
                if [ "$2" = "after" ] ; then
                    PATH=$PATH:$1
                else
                    PATH=$1:$PATH
                fi
        esac
    }

    SHELL=/bin/bash
    # Only display echos from profile.d scripts if we are no login shell
    # and interactive - otherwise just process them to set envvars
    for i in /etc/profile.d/*.sh; do
        if [ -r "$i" ]; then
            if [ "$PS1" ]; then
                . "$i"
            else
                . "$i" >/dev/null
            fi
        fi
    done

    unset i
    unset -f pathmunge

    if [ -x /usr/bin/id ]; then
        if [ -z "$EUID" ]; then
            # ksh workaround
            EUID=`id -u`
            UID=`id -ru`
        fi
        USER="`id -un`"
        LOGNAME=$USER
        MAIL="/var/spool/mail/$USER"
    fi

    HOSTNAME=`/usr/bin/hostname 2>/dev/null`
    HISTSIZE=2000

    if [ "$HISTCONTROL" = "ignorespace" ] ; then
        export HISTCONTROL=ignoreboth
    else
        export HISTCONTROL=ignoredups
    fi

    export PATH USER LOGNAME MAIL HOSTNAME HISTSIZE HISTCONTROL

fi
# vim:ts=4:sw=4

# some more ls aliases
alias ll='ls -alFhtr'
alias l='ls -CF'

alias ..='cd ..'
alias ...='cd ../..'

alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'
alias df='sudo df -h'
alias du='sudo du -h'
alias v='sudo vim'
alias ss='sudo su'
alias ps='ps -aef'
alias ports='sudo netstat -tulpen'
alias nlog='tail -n 100 /var/log/syslog'
alias lastn='last -n 20'

extract() {
if [ -f $1 ] ; then
     case $1 in
         *.tar.bz2)   tar xvjf $1   ;;
         *.tar.gz)    tar xvzf $1   ;;
         *.bz2)       bunzip2 $1    ;;
         *.rar)       unrar x $1    ;;
         *.gz)        gunzip $1     ;;
         *.tar)       tar xvf $1    ;;
         *.tbz2)      tar xvjf $1   ;;
         *.tgz)       tar xvzf $1   ;;
         *.zip)       unzip $1      ;;
         *.Z)         uncompress $1 ;;
         *.7z)        7z x $1       ;;
         *)           echo "'$1' cannot be extracted via extract" ;;
     esac
else
     echo "'$1' is not a valid file"
fi
}

tarzip(){
 if [ -z $1 ]; then
   echo "useage: compress filename Directory/"
 fi
 if [ -d "$2" ]; then
        cmd="tar -zcvf $1.tar.gz  $2"
        echo $cmd
        sleep 2
        $cmd
 else
        echo "useage: compress filename Directory/file"
 fi
}

export LC_CTYPE=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export SVN_EDITOR=vim