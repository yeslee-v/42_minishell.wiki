# GNU Readline Library
[원문 출처](https://tiswww.case.edu/php/chet/readline/readline.html)


### Pogramming with GNU Readline

> Many programs provide a command line interface, such as `mail`, `ftp`, and `sh`. For such programs, the default behaviour of Readline is sufficient. This section describes how to use Readline in the simplest way possible, perhaps to replace calls in your code to `gets()` or `fgets()`.

+ 많은 프로그램이 `main`, `ftp`,`sh` 과 같은 커맨드라인 인터페이스를 제공합니다. 이런 프로그램들은 `Readline` 의 기본 동작으로도 충분히 사용할 수 있습니다. 이 섹션에서는 가능한 가장 간단한 방법으로 `get()`, `fget()` 과 같은 기능을 대체할 수 있는  `Readline` 라이브러리 사용법을 설명합니다. 

> The function `readline()` prints a prompt prompt and then reads and returns a single line of text from the user. If prompt is `NULL` or the empty string, no prompt is displayed. The line `readline` returns is allocated with `malloc()`; the caller should `free()` the line when it has finished with it. The declaration for `readline` in ANSI C is

+ `readline()` 함수는 프롬포트를 출력한 사용자가 입력한 텍스트 한 줄을 읽고 반환해줍니다. 프롬포트가 `NULL`이거나 빈 문자열이면 해당 문자열은 표시되지 않습니다. 반환되는 문자열은 `malloc()`으로 할당되며, 호출이 완료되면 해당 라인의 메모리 할당을 해제해야 합니다. `ANSI C` 에서 `readline()` 함수의 선언은 다음과 같습니다.

```c
char *readline (const char *prompt);

char *line = readline("Enter a line : ");
```

> in order to read a line of text from the user. The line returned has the final newline removed, so only the text remains.
>
> If `readline` encounters an `EOF` while reading the line, and the line is empty at that point, then `(char *)NULL` is returned. Otherwise, the line is ended just as if a newline had been typed.



+ `readline()` 함수는 사용자로부터 입력을 받아온 뒤, 문자열의 개행문자를 제거해 텍스트만을 반환해줍니다.
+ 라인을 읽는 동안 `EOF`가 발생하고 해당 시점에서 문자열이 비어있는 경우 `NULL` 이 반환됩니다. 만약 입력받은 문자열과 `EOF` 가 함께 입력되면 새 줄을 입력한 것처럼 라인이 종료됩니다.

>  If you want the user to be able to get at the line later, (with C-p for example), you must call add_history() to save the line away in a history list of such lines.

+ 사용자가 나중에 히스토리 기능을 활용해 커맨드 라인을 찾을 수 있게 하려면 `add_history()` 함수를 호출해 히스토리 목록을 저장해야합니다.

```c
add_history(line);
```



+ `Redisplay` 관련 함수

  + `void rl_redisplay(void)`

    > ​	Change what's displayed on the screen to reflect the current contents of `rl_line_buffer`

    + 화면에 표시되는 내용을 변경해 현재 `rl_line_buffer` 내용을 반영합니다.

  + `void rl_on_new_line(void)`

    > ​	Tell the update functions that we have moved onto a new (empty) line, usually after outputting a newline.

    + 새 라인을 출력한 후 새 라인으로 이동했다라고 상태를 업데이트 합니다.

+ `Utlity` 함수

  + ​	`void rl_replace_line(const char *text, int clear_undo)`

    > ​	Replace the contents of `rl_line_buffer` with `text`. The point and mark are preserved, if possible. If `clear_undo` is non-zero, the undo list associated with the current line is cleared.

    + `rl_line_buffer` 의 값을 `text`로 들어오는 문자열로 바꿔줍니다. 가능한 `point`, `mark` 는 보존됩니다. `clear_undo`가 0이 아니면 현재 라인과 관련된 `undo list` 는 지워집니다.