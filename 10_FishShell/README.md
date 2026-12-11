# link

- [예전 zsh shell에 power10k설치방법정리(zsh설치정리)](https://github.com/YoungHaKim7/Shell_Script?tab=readme-ov-file#power10k-install))

<hr />

- [fishshell-tutorial튜토리얼](#fishshell-tutorial)
- [fishshell-hitory-폴더](#fishshell-hitory-폴더)
- [디폴트셸로 쓰기fishshell을-default-shell-세팅하기](#fishshell을-default-shell-세팅하기)
  - [기본세팅 예시fishshell-configfish기본-셋](#fishshell-configfish기본-셋) 

- [FishShell Plugins플러그인 설치](#fish에-plugin-설치-하기)
  - [starship이-가장-깔끔테마는-이게-낫다-그냥-이걸로-바로-세팅하자](#starship이-가장-깔끔테마는-이게-낫다-그냥-이걸로-바로-세팅하자)
  - [#oh-my-fish-쉘-꾸미기](#oh-my-fish-쉘-꾸미기)
  - [zsh-path-다수의-폴더를-설정해-주기](#zsh-path-다수의-폴더를-설정해-주기)
  - [`cd...`--zsh처럼-하게-기능-만들기](#cd--zsh처럼-하게-기능-만들기)

- 키 내맘대로 설정하기(key bindings)
  - [key binding](#key-binding)

<hr>

- [외국사람의-dotfilesfish도-있다](#외국사람의-dotfilesfish도-있다)

<hr>

- [sdkman-설치java-kotlin](#sdkman-설치java-kotlin)
  - [java-kotlingradleandroid-maven-setting](#java-kotlingradleandroid-maven-setting) 

<hr />

- [`z -c` 하면 존재하지 않는 폴더 다 지워줌 굿.](#z-존재하지-않는-디렉토리-클린하게-만들기)
  - [스택오버플로우_fishshell history clean하게 만들기](https://stackoverflow.com/questions/47890353/clear-fish-shell-history-permanently-across-sessions)

<hr>

# fish PATH설정 모음

```fish
fish_add_path "$HOME/.cargo/bin"
# fish_add_path "$HOME/.wasmer/bin"
#fish_add_path "$HOME/.emacs.d/bin"
fish_add_path -U ~/.config/emacs/bin
fish_add_path "$HOME/vulkan/vulkansdk-linux-x86_64-1.4.357.1/1.4.357.1/x86_64/bin"

# Vulkan SDK PATH
set -gx VULKAN_SDK $HOME/vulkan/vulkansdk-linux-x86_64-1.4.357.1/1.4.357.1/x86_64
# set -gx LD_LIBRARY_PATH "$VULKAN_SDK/lib:" $LD_LIBRARY_PATH
set -gx LD_LIBRARY_PATH "$VULKAN_SDK/lib" $LD_LIBRARY_PATH
set -gx VK_ADD_LAYER_PATH "$VULKAN_SDK/share/vulkan/explicit_layer.d" $VK_ADD_LAYER_PATH
set -gx PKG_CONFIG_PATH "$VULKAN_SDK/lib/VulkanLoader/lib/pkgconfig" "$VULKAN_SDK/share/pkgconfig" "$VULKAN_SDK/lib/pkgconfig" $PKG_CONFIG_PATH
set -gx CMAKE_PREFIX_PATH "$VULKAN_SDK" "$VULKAN_SDK/lib/VulkanLoader"

# SDL3 PATH
set -gx LD_LIBRARY_PATH /usr/local/lib

# C++ PATH
set -gx CPLUS_INCLUDE_PATH /usr/include/c++/13 /usr/include/x86_64-linux-gnu/c++/13 /usr/lib/gcc/x86_64-linux-gnu/13 /usr/lib/gcc/x86_64-linux-gnu/14 $CPLUS_INCLUDE_PATH

set -gx PATH "/home/y/.pixi/bin" $PATH

```


- `.fish/config.fish`
  - https://vulkan.lunarg.com/doc/sdk/1.4.357.1/linux/getting_started.html

```fish
fish_add_path "$HOME/vulkan/vulkansdk-linux-x86_64-1.4.357.1/1.4.357.1/x86_64/bin"

# Vulkan SDK PATH
set -gx VULKAN_SDK $HOME/vulkan/vulkansdk-linux-x86_64-1.4.357.1/1.4.357.1/x86_64
# set -gx LD_LIBRARY_PATH "$VULKAN_SDK/lib:" $LD_LIBRARY_PATH
set -gx LD_LIBRARY_PATH "$VULKAN_SDK/lib" $LD_LIBRARY_PATH
set -gx VK_ADD_LAYER_PATH "$VULKAN_SDK/share/vulkan/explicit_layer.d" $VK_ADD_LAYER_PATH
set -gx PKG_CONFIG_PATH "$VULKAN_SDK/lib/VulkanLoader/lib/pkgconfig" "$VULKAN_SDK/share/pkgconfig" "$VULKAN_SDK/lib/pkgconfig" $PKG_CONFIG_PATH
set -gx CMAKE_PREFIX_PATH "$VULKAN_SDK" "$VULKAN_SDK/lib/VulkanLoader"
```


Notes on the translation:

- `set -gx VAR val` replaces `export VAR=val` (global + exported).
- The `${VAR:+:$VAR}` idiom ("append `:$VAR` only if set, no dangling colon") needs no fish equivalent: an unset `$VAR` expands to **zero list elements**, and fish joins list elements with `:` on export. So trailing `$VAR` on the `set` line gives identical semantics.
- Your first line `export LD_LIBRARY_PATH` had no assignment — in fish that's just `set -gx LD_LIBRARY_PATH` (a no-op for vars inherited from the environment, which are already exported). I assumed the assignment from the Vulkan SDK's `setup-env.sh`; drop the first line if you set `LD_LIBRARY_PATH` elsewhere.
- `CMAKE_PREFIX_PATH` wasn't appended to in your original, so it's a plain overwrite here too.

# key binding[|🔝|](#link)

- https://fishshell.com/docs/current/cmds/bind.html

```fish
# Insert "intellshell search" with Ctrl+ Alt+Space
bind \e\x00 'commandline -i "intelli-shell search -i"'
```

# FishShell Install[|🔝|](#link)

1. Fishshell
2. oh-my https://github.com/oh-my-fish/oh-my-fish
3. [fisher install](#fish에-plugin-설치-하기)
4. 다 설정하고 마지막으로 디폴트셸(How do I set fish as the default shell)로 fishshell로 세팅하기
  - Then `chsh -s /usr/local/bin/fish`

# fishshell을 Default shell 세팅하기[|🔝|](#link)

- In `/etc/shells`, add `/usr/local/bin/fish`:

```
vi /etc/shells
```

# List of acceptable shells for chpass(1).[|🔝|](#link)
- Ftpd will not allow users to connect who are not using
- one of these shells.

```
/bin/bash
/bin/csh
/bin/ksh
/bin/sh
/bin/tcsh
/bin/zsh
/usr/local/bin/fish
```

- Then `chsh -s /usr/local/bin/fish`.
```bash
which fish
```
해서 fish경로(which로 경로 확인) 에 맞춰서 `chsh`해주면 된다.

```bash
chsh -s /usr/local/bin/fish

# or
chsh -s `which fish`
```

- https://askubuntu.com/questions/26439/how-do-i-set-fish-as-the-default-shell

# FishShell Tutorial[|🔝|](#link)
- https://github.com/jorgebucaran/cookbook.fish

# FishShell[|🔝|](#link)

- https://fishshell.com/

```bash
./config/fish
  
```

# fishshell default 세팅하기[|🔝|](#link)
- https://stackoverflow.com/questions/453236/how-can-i-set-my-default-shell-on-a-mac-e-g-to-fish

# Fish Shell 에 PATH추가 하기[|🔝|](#link)

- `echo $PATH`로 잘 들어갔나 확인하기
```bash
echo $PATH
```

```
set -U fish_user_paths $HOME/utilities/nvim-macos/bin/ $fish_user_paths


set -U fish_user_paths $HOME/.cargo/bin $fish_user_paths
```
- https://velog.io/@agiletalk/Fish-Shell%EC%97%90-PATH-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0
- 명령어 쓰고 뒤에 쓰면 끝 편하네 
  - https://fishshell.com/docs/current/cmds/fish_add_path.html

- 잘못 쓴 PATH 지우기
  - https://superuser.com/questions/776008/how-to-remove-a-path-from-path-variable-in-fish
  ```
  set --erase --universal fish_user_paths[5]
  ```

- function만들어 주기
```
function addpaths
    contains -- $argv $fish_user_paths
       or set -U fish_user_paths $fish_user_paths $argv
    echo "Updated PATH: $PATH"
end
```

- path remove지우는 function만들기
```
function removepath
    if set -l index (contains -i $argv[1] $PATH)
        set --erase --universal fish_user_paths[$index]
        echo "Updated PATH: $PATH"
    else
        echo "$argv[1] not found in PATH: $PATH"
    end
end
```

- 테스트
```
Example Usage:

$ addpaths /etc /usr/libexec
Modifying PATH: /usr/local/bin /usr/bin /bin /usr/sbin /sbin
Updated PATH: /etc /usr/libexec /usr/local/bin /usr/bin /bin /usr/sbin /sbin

$ removepath /usr/libexec
Modifying PATH: /etc /usr/libexec /usr/local/bin /usr/bin /bin /usr/sbin /sbin
Updated PATH: /etc /usr/local/bin /usr/bin /bin /usr/sbin /sbin

```

- https://superuser.com/questions/776008/how-to-remove-a-path-from-path-variable-in-fish

<hr>

# starship이 가장 깔끔(테마는 이게 낫다. 그냥 이걸로 바로 세팅하자)[|🔝|](#link)

https://starship.rs/ko-kr/

<hr>

# Fish에 Plugin 설치 하기[[🔝]](#link)

- 플러그인 매니져
  - https://github.com/jorgebucaran/fisher

- https://github.com/jethrokuan/z


<hr>

# Plugin[|🔝|](#link)

- https://www.reddit.com/r/fishshell/comments/t9yinj/what_are_your_favorite_fish_plugins/

```
fisher install jethrokuan/z
fisher install oh-my-fish/plugin-ssh
fisher install patrickf3139/colored-man-pages
fisher install axkirillov/tokyonight-fish
fisher install nickeb96/expanddots
fisher install jorgebucaran/nvm.fish
```
# fish플러그인 업데이트(`fisher update`)

```bash
fisher update
```

<hr>

# oh-my-fish (쉘 꾸미기)[|🔝|](#link)
- https://github.com/oh-my-fish/oh-my-fish
- ohmyfish
  - https://github.com/oh-my-fish/oh-my-fish/blob/master/docs/Themes.md

```bash
curl https://raw.githubusercontent.com/oh-my-fish/oh-my-fish/master/bin/install > install
fish install --path=~/.local/share/omf --config=~/.config/omf
```

# 한국사람이 정리해줌[|🔝|](#link)
https://blog.youngbin.xyz/2015-07-30-install-fish-then-customize-it-with-oh-my-fish/

# z 설치하기[|🔝|](#link)

- https://github.com/jorgebucaran/fisher
- https://github.com/jethrokuan/z

# FishShell Hitory 폴더[|🔝|](#link)

- typically 
```
~/.local/share/fish/fish_history
```

- https://fishshell.com/docs/current/cmds/history.html

# FishShell (config.fish기본 셋)[|🔝|](#link)

- `echo $MOJO_PATH` 하면 PATH 잡힘(1회성 -gx 넣어서 안에 넣어주자)
```sh
set MOJO_PATH $(modular config mojo.path)
```

```fish
# Add HomeBrew's bin directory to path so you can use HomeBrew's binaries like `starship`
# Fish uses `fish_add_path` instead of `export PATH` modify $PATH.
# macOS PATH(homebrew)
fish_add_path "/opt/homebrew/bin/"

fish_add_path "$HOME/.local/bin"
fish_add_path "$HOME/utilities/nvim-macos"
fish_add_path "$HOME/utilities/zig_0_12"
fish_add_path "$HOME/utilities/zls/zig-out/bin"
fish_add_path "$HOME/.cargo/bin"
fish_add_path "$HOME/.wasmer/bin"


if status is-interactive
    # Commands to run in interactive sessions can go here

# add Path
function addpaths
    contains -- $argv $fish_user_paths
       or set -U fish_user_paths $fish_user_paths $argv
    echo "Updated PATH: $PATH"
end

# Remove path
function removepath
    if set -l index (contains -i $argv[1] $PATH)
        set --erase --universal fish_user_paths[$index]
        echo "Updated PATH: $PATH"
    else
        echo "$argv[1] not found in PATH: $PATH"
    end

end

## Mojo PATH
set -gx MOJO_PATH $(modular config mojo.path)
set -gx MODULAR_HOME $HOME/.modular
## Mojo MAX
set -gx MAX_PATH $(modular config max.path)
set -gx MAX_PATH $HOME/.modular/bin

## C++ PATH
set -gx CPLUS_INCLUDE_PATH /usr/include/c++/11 /usr/include/x86_64-linux-gnu/c++/11 /usr/lib/gcc/x86_64-linux-gnu/11 /usr/lib/gcc/x86_64-linux-gnu/12 $CPLUS_INCLUDE_PATH


# WASM (wasmer run)
set -gx WASMER_DIR $HOME/.wasmer

end

# Enable Starship prompt
starship init fish | source

# Wasmer
export WASMER_DIR="/Users/g/.wasmer"
[ -s "$WASMER_DIR/wasmer.sh" ] && source "$WASMER_DIR/wasmer.sh"
```

# zsh PATH 다수의 폴더를 설정해 주기[|🔝|](#link)

- https://github.com/fish-shell/fish-shell/issues/527
  - 한칸 띄우고 연속으로 입력해 주면 된다. zsh는 세미콜론(:)으로 구분 하지만 FishShell은 띄어 쓰기로 구분한다.
    
```
set -gx PATH /opt/qt/Tools/QtCreator/bin /opt/qt/5.0.0/gcc_64/bin $PATH
```

# cd ... zsh처럼 하게 기능 만들기[|🔝|](#link)
https://github.com/fish-shell/fish-shell/issues/2671

- 쉬운거 그냥 플러그인 설치하자 ㅋㅋ

```
fisher install nickeb96/expanddots


fisher add nickeb96/expanddots
```

```bash
function cd --description "Change directory"

    # Skip history in subshells
    if status --is-command-substitution
        builtin cd $argv
        return $status
    end

    # Avoid set completions
    set -l previous $PWD

    if test $argv[1] = - ^/dev/null
        if test "$__fish_cd_direction" = next ^/dev/null
            nextd
        else
            prevd
        end
        return $status
    end

    # Path replacement - in /home/alfa/Music, `cd alfa bravo` should go to /home/bravo/Music
    if set -q argv[2]
        set argv[1] (string replace -- $argv[1] $argv[2] $PWD)
    end

    # If argument consists solely of dots, go up number of dots - 1 directories - `cd ...` goes up to the grandparent
    if string match -qr '^\.{3,}$' -- $argv[1]
        # Only do this if there's no directory called "..." - which is theoretically allowed
        test -d $argv[1]; or set argv[1] (string replace "." "" -- $argv[1] | string replace -a "." "../")
    end

    builtin cd $argv[1]
    set -l cd_status $status

    if test $cd_status = 0 -a "$PWD" != "$previous"
        set -g dirprev $dirprev $previous
        set -e dirnext
        set -g __fish_cd_direction prev
    end

    return $cd_status
end
```

# 외국사람의 dotfiles(fish도 있다.)[|🔝|](#link)

- https://github.com/antoniosarosi/dotfiles

<hr>

# Java, Kotlin,gradle,android, maven Setting[|🔝|](#link)

# sdkman 설치(Java, Kotlin)[|🔝|](#link)

- https://github.com/reitzig/sdkman-for-fish

```
fisher install reitzig/sdkman-for-fish@v2.1.0
```

- path 잡아주기
```
set -g __sdkman_custom_dir /opt/homebrew/opt/sdkman-cli/libexec
```
https://www.thinkbinary.co.uk/2024/01/07/setting-up-sdkman-with-fish-and-homebrew


# justfile(Java)

```justfile
target := "out"

r:
	rm -rf {{target}}
	mkdir {{target}}
	javac -cp src src/Main.java -d {{target}}
	java -cp {{target}} Main

b:
	javac -cp src src/Main.java -d {{target}}
	java -cp {{target}} Main

d:
	wget https://repo1.maven.org/maven2/org/junit/platform/junit-platform-console-standalone/1.9.3/junit-platform-console-standalone-1.9.3.jar

t:
	java -jar ./junit-platform-console-standalone-1.9.3.jar --class-path out --scan-class-path

clean:
	rm -rf *.jar ./{{target}}

init:
	mkdir src
	echo "public class Main {" >> src/Main.java
	echo "	public static void main(String[] args) {" >> src/Main.java
	echo "		System.out.println(\42Hello World. Java\42);" >> src/Main.java
	echo "	}" >> src/Main.java
	echo "}" >> src/Main.java	
```

# sdkman(fishshell install)[|🔝|](#link)

- https://github.com/reitzig/sdkman-for-fish
  - https://github.com/reitzig/sdkman-for-fish/issues/34
    - https://github.com/reitzig/sdkman-for-fish/blob/c9fd8d58f2972c8664db6645ea37a3e35f2f5afb/conf.d/sdk.fish#L10

# gradle setting(FishShell)[|🔝|](#link)
- gradle and react-native with fish shell
  - https://stackoverflow.com/questions/34575272/gradle-and-react-native-with-fish-shell


# Java, Kotlin,gradle,android, maven Setting(FishShell)[|🔝|](#link)
- https://gist.github.com/guilherfp/068f15bb9aa195c844aa5cd6341ee7a4

- `config.fish`


```fish
alias unset 'set --erase'
alias rmraf 'rm -rf'
alias faker 'faker-cli --locale pt_BR'
alias clipboard 'copy-paste copy'
alias docker-minikube 'eval (minikube docker-env)'
alias make-all-mine 'sudo chown guilherfp:guilherfp'
alias listen-ports 'sudo lsof -i -P -n | grep LISTEN'
# Java
set -gx JAVA_HOME /home/guilherfp/.sdkman/candidates/java/current
set -gx PATH $JAVA_HOME/bin $PATH
# Android
set -gx ANDROID_HOME /home/guilherfp/Android/Sdk
set -gx PATH $ANDROID_HOME/platform-tools $PATH
set -gx PATH $ANDROID_HOME/tools $PATH
# Maven
set -gx MAVEN_OPTS '-XX:+TieredCompilation -XX:TieredStopAtLevel=1'
set -gx MAVEN_HOME /home/guilherfp/.sdkman/candidates/maven/current
set -gx PATH $MAVEN_HOME/bin $PATH
# Gradle
set -gx GRADLE_HOME /home/guilherfp/.sdkman/candidates/gradle/current
set -gx PATH $GRADLE_HOME/bin $PATH
# Kotlin
set -gx KOTLIN_HOME /home/guilherfp/.sdkman/candidates/kotlin/current
set -gx PATH $KOTLIN_HOME/bin $PATH

```

<hr />

# `z` 존재하지 않는 디렉토리 클린하게 만들기[|🔝|](#link)

- https://github.com/jethrokuan/z
  - https://github.com/jethrokuan/z/blob/master/man/man1/z.md

```
$ z -c
/Users/g/.local/share/z/data cleaned!
```
