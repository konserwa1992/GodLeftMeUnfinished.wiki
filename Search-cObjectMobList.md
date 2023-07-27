In the beginning, I am looking for the identification number of any NPC, for which I will use the code that I found earlier. It is a function call to use a skill on an NPC, but if you already found address of selected monster ID could be fine too. 
 
![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/134a2892-aaa6-4211-a527-82c5af059bf7)

In the RAX register, we have its number, and we are searching for it in the game's memory.

![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/054d953f-d09e-4a73-b446-f4244376190b)

One of these addresses will be used to read the list of identification numbers and pointers to objects.

![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/4dd06113-1636-4b9c-91c3-5f32c8c9671f)

Both instructions are promising as they both appear to operate on arrays, but only the highlighted one is used for reading.

Let's proceed to the function call that uses this ID.

![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/fc8a46ca-65c6-4fd1-8a8a-7a4db4c8ba43)
![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/ada21723-195e-492e-8527-3f9600f3b9ce)

We are now reaching the next array, this time containing pointers to objects (NPCs). The breakpoint will be suitable for this case as well, even though it was originally intended for monsters. Let's proceed with the analysis of the function call using this ID.

movsxd  rcx,edx
mov rbx,[rax+rcx*8+00022078]

[trose.exe+111BD18]+ID*8+22078



