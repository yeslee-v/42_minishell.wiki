# Pipe

### 들어가기에 앞서
- pipe에 대한 이해를 높이기 위해, 이전에 minishell 선행 과제인 '[pipex](https://github.com/42seoul-translation/subject_ko/blob/master/pipex/pipex.md)'을 수행하였다.


### pipex에서의 멀티 파이프
- minishell의 멀티 파이프와는 다르게 pipex 과제의 보너스는 다음과 같은 구조로 이루어져 있다.
`./pipe infile cmd1 cmd2 file2`


#### 사용 함수
1. wait
2. dup2
3. execve
4. fork
5. perror
6. exit


