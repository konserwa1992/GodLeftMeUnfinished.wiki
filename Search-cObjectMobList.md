Na poczatku szukam numery identyfikacyjnego dowolnego NPC, do tego użyje kodu który znalazłem wcześniej. Jest to wywołanie funkcji używania umiejętności na npc.

 
![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/134a2892-aaa6-4211-a527-82c5af059bf7)

W rejestrze RAX mamy jego numer, wyszukujemy go w pamięci gry.

![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/054d953f-d09e-4a73-b446-f4244376190b)

Jeden z tych adresów będzie wykorzystywany podczas odczytu listy numerów identyfikacyjnych oraz wskaźników do obiektów.

![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/4dd06113-1636-4b9c-91c3-5f32c8c9671f)

Obie instrukcje są obiecujące bo obie wyglądają na takie operujące na tablicach, jednak tylko ta zaznaczona służy do odczytu odczytu.

Przejdźmy do wywołania funkcji która używa tego id.

![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/fc8a46ca-65c6-4fd1-8a8a-7a4db4c8ba43)
![obraz](https://github.com/konserwa1992/GodLeftMeUnfinished/assets/38973532/ada21723-195e-492e-8527-3f9600f3b9ce)

Dochodzimy do kolejnej tablicy tym razem wskaźników do obiektów(NPC), breakpoint akurat w tym przypadku nie będize dotyczył potworów mimo wszystko nadaje się i do tego.

movsxd  rcx,edx
mov rbx,[rax+rcx*8+00022078]

[trose.exe+111BD18]+ID*8+22078



