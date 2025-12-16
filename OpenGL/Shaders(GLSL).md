- max amount of attributes can be applied on vertex/GPU can handle --> 16
- Snippet to check the max no. of attributes a gpu can handle:-
```
int maxAttribs;
glGetIntegerv(GL_MAX_VERTEX_ATTRIBS, &maxAttribs);
printf("Maximum vertex attributes supported: %d\n", maxAttribs);
```

**GLSL** :-
1. Vectors :-
	1.  `vecn`: the default vector of `n` floats.
	2. `bvecn`: a vector of `n` booleans.
	3. `ivecn`: a vector of `n` integers.
	4. `uvecn`: a vector of `n` unsigned integers.
	5. `dvecn`: a vector of `n` double components.
2. Matrices

