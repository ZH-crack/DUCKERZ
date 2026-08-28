<img width="1058" height="326" alt="2026-08-28_14-55-10" src="https://github.com/user-attachments/assets/f4bb1312-997a-4676-acf2-42e89fc2117b" />

Решение:
1.Определяем что это за приложение:
```bash
  file tcp_like       
  tcp_like: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, BuildID[sha1]=1536c113f952a7d69b2d48edb8a9bd3da1897a85, for GNU/Linux 3.2.0, not stripped
```

2.Открываем tcp_like в декомпиляторе(у меня Binary Ninja). Находим функцию main:
```c
  004019ad    int32_t main(int32_t argc, char** argv, char** envp)
  
  004019c1        srand(x: time(nullptr))
  004019d2        char var_28[0x20]
  004019d2        generate_random_string(&var_28, 0x11)
  004019ed        printf(format: "SYN: %s\n", &var_28)
  004019f9        encode(&var_28)
  00401a0d        printf(format: "ACK: ")
  00401a28        char var_48[0x20]
  00401a28        __isoc99_scanf(format: "%16s", &var_48)
  00401a28        
  00401a42        if (strcmp(&var_48, &var_28) != 0)
  00401a5f            puts(str: "Incorrect input")
  00401a42        else
  00401a4e            puts(str: "DUCKERZ{**************}")
  00401a4e        
  00401a6a        return 0
```
2.1.Сначала создаётся строка длинной 16 символов:
```c
  generate_random_string(&var_28, 0x11);
  printf("SYN: %s\n", &var_28);
  encode(&var_28);
```
16, так как 0х11 = 17.

Далее generate_random_string() делает:
```c
  for (int32_t i = 0; i < arg2 - 1; i++)
      arg1[i] = charset[rand() % 0x3e];
  
  arg1[arg2 - 1] = 0;
```
Таким образом:
```plain
  17 байт = 16 случайных символов + '\0'
```
После показа рандомной строки, программа вызывает ```c encode(&var_28);```, причём encode() изменяет исходную строку прямо в памяти. После этого программа сравнивает наш ввод с уже изменённой строкой:
```c
  strcmp(user_input, encoded_syn)
```
=> Нужно реализовать encode() и получить encoded SYN

2.2.Реализуем bitwise() на Python:
```python
  def bitwise(arg1, arg2, arg3):
    r = (arg1 + arg2 * 3) % 3

    if r == 0:
        arg1 &= arg3
    elif r == 1:
        arg1 ^= arg3
    else:
        arg1 |= arg3

    arg1 = arg1 % 0x5e + 0x21

    if arg1 == 0x20:
        arg1 = 0x5f

    return arg1
```
Но так как в C ```c char ``` может быть signed char, а после арифметики происходит приведение типов. Поэтому для строго идентичного поведения лучше учитывать signed 8-bit:
```python
  def signed_char(x):
      x &= 0xff
      return x - 256 if x >= 128 else x
```
И
```python
  def c_mod(a, b):
      return a - int(a / b) * b
```
Это позволяет максимально точно имитировать C.

2.3.1.Разбираем encode(). В начале:
```c
  int32_t var_1c = 0;
  
  while (true)
  {
      result = strlen(arg1);
  
      if (var_1c >= result)
          break;
```
то есть:
```python
  for i in range(len(s)):
```
Обрабатывается каждый символ отдельно.

2.3.2.Первое условие:
```c
  if ((var_1c & 1) == 0)
  {
      arg1[i] = bitwise(arg1[i], i, 0x25);
      arg1[i] = bitwise(arg1[i], i + 1, 0x22);
      arg1[i] = bitwise(arg1[i], i + 2, 2);
  }
```
В python:
```python
  if i % 2 == 0:
      data[i] = bitwise(data[i], i,     0x25)
      data[i] = bitwise(data[i], i + 1, 0x22)
      data[i] = bitwise(data[i], i + 2, 2)
```

2.3.3. И вот так, переделывая код, в итоге мы получим
```python
  #!/usr/bin/env python3
  
  
  def bitwise(x, i, k):
      # char в C
      x &= 0xff
  
      # Для ASCII SYN signed/unsigned различия здесь несущественны
      r = (x + i * 3) % 3
  
      if r == 0:
          x &= k
      elif r == 1:
          x ^= k
      else:
          x |= k
  
      # char -> результат
      x &= 0xff
  
      # Важно: после bitwise результат всегда printable
      x = (x % 0x5e) + 0x21
  
      if x == 0x20:
          x = 0x5f
  
      return x
  
  
  def encode(s):
      a = list(s.encode("latin1"))
  
      for i in range(len(a)):
  
          # if ((i & 1) == 0)
          if (i & 1) == 0:
              a[i] = bitwise(a[i], i,     0x25)
              a[i] = bitwise(a[i], i + 1, 0x22)
              a[i] = bitwise(a[i], i + 2, 2)
  
          # if (i % 3 == 0)
          if i % 3 == 0:
              a[i] = bitwise(a[i], i,     3)
              a[i] = bitwise(a[i], i + 1, 7)
              a[i] = bitwise(a[i], i + 2, 0x45)
  
          # if ((i & 3) == 0)
          if (i & 3) == 0:
              a[i] = (a[i] + 8) & 0xff
              a[i] = bitwise(a[i], i, 3)
  
          # if (i % 5 == 0)
          if i % 5 == 0:
              a[i] = bitwise(a[i], i, 4)
              a[i] = bitwise(a[i], i + 1, 6)
  
          # switch(i)
          if i == 6:
              a[i] = bitwise(a[i], i, 0x10)
              a[i] = bitwise(a[i], i + 1, 0x20)
  
          elif i == 7:
              a[i] = bitwise(a[i], i, 5)
  
          elif i == 8:
              a[i] = (a[i] + 1) & 0xff
              a[i] = bitwise(a[i], i, 3)
  
          elif i == 9:
              a[i] = bitwise(a[i], i, 2)
              a[i] = bitwise(a[i], i + 1, 1)
  
          elif i == 10:
              a[i] = bitwise(a[i], i, 8)
  
          elif i == 11:
              a[i] = bitwise(a[i], i, 4)
              a[i] = bitwise(a[i], i + 1, 2)
  
          elif i == 12:
              a[i] = bitwise(a[i], i, 6)
              a[i] = bitwise(a[i], i + 1, 0x10)
  
          elif i == 13:
              a[i] = bitwise(a[i], i, 0x5b)
              a[i] = bitwise(a[i], i + 1, 7)
  
          elif i == 15:
              a[i] = bitwise(a[i], i, 4)
              a[i] = bitwise(a[i], i + 1, 0x6b)
  
          elif i == 16:
              a[i] = bitwise(a[i], i, 8)
              a[i] = bitwise(a[i], i + 1, 5)
  
      return bytes(a).decode("latin1")
  
  
  if __name__ == "__main__":
      syn = input("SYN: ").strip()
  
      print("ACK:", encode(syn))
```

3.Получаем наш SYN:
```bash
  └─$ nc tasks.duckerz.ru 30019
  SYN: HYk8fIIBSJcaZLVZ
  ACK:
```
используем скрипт для HYk8fIIBSJcaZLVZ и вписываем результат в ACK:
```bash
  └─$ nc tasks.duckerz.ru 30019
  SYN: HYk8fIIBSJcaZLVZ
  ACK: DYt*L19!pf)KV`!+
  DUCKERZ{I_LIkE_TCP}
```
