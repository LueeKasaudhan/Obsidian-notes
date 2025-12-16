```
int main ( int argc , char *argv[] , char *envp[] )
{
	for ( int i = 0 ; envp[i] != (char *)0 ; i++ )
	{
		printf( "%s \n" , envp[i] );
	}
	exit(0);
}
here the arguments in main does this :- 

argv[argc]

prints all the environment variable.
which is done by the `env` command in linux.

int main ( int argc , char *argv[] )
{
	extern char **environ;

	// same as previous code snippet just using the external variable environ.
}

```

