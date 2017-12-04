## Welcome to the voltron wiki!


## str_startswith
```C
int str_startswith(const char* source, const char* search_value, const int ignore_case);
```
Geriye _**boolean int**_ döner. 0 ise başarılı diğer tüm değerler başarısız anlamında.
```C
str_startswith("merhaba dunya", "mer", 0);// true zero
str_startswith("  dunya", " ", 0); //true zero
str_startswith("merhaba dunya", "MerHABA ", 0); //true zero

str_startswith("Rock' In the free world!", "Rock ", 1); //false non zero
str_startswith("kim demiş su olmaz kim demis bu olmaz. kim yazmis kanunlari kim yazmis kitabi?", "Kim", 1);//false non zero
str_startswith("merhaba dunya", "MerHABA ", 1); //false non zero
```

## str_endwith
```C
int str_endswith(const char *source, const char *search_value, const int ignore_case);
```
Geriye _**boolean int**_ döner. 0 ise başarılı diğer tüm değerler başarısız anlamında.
```C
str_endswith("neil young still rock!", " young still rock!", 1); //true zero
str_endswith("merhaba dunya", "Dunya", 0); //true zero
str_endswith("blahh blalh  ", " ", 0); //true zero

str_endswith("merhaba dunya", "  dunya", 0); //false non zero
str_endswith("merhaba dunya", " dunya ", 0); //false non zero
str_endswith("selamlar nasilsin nasil gidiyoR", "GiDiYOr", 1); //false non zero
```