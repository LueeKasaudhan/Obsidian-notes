log.Fatal(err) --> kills the program after printing the message like log.Print(), calls os.Exit --> immediately terminates the program.

make([]byte, 8) --> [[Data types]] : works only for slice, maps and channels data type, because make only manages runtime managed structure and they are that type.

fp.Read(data) --> fp is a file descriptor wrapper and it reads the data it's pointing to, into the data variable. Read just writes into the memory array that the slice header points to.

bytes.IndexByte(data, '\n') --> finds the desired character from the variable and returns it's index --> works on only bytes slices []byte. returns -1 if missing.

string(data[:i]) --> convert a byte slice into go string. copies bytes from slice into string buffer, it copies because the slices are mutable but strings are immutable.