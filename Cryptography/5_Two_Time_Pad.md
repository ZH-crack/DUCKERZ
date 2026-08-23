<img width="1058" height="335" alt="2026-08-23_15-29-01" src="https://github.com/user-attachments/assets/1400b748-2e69-4560-a00a-1e95eeca3f44" />
ciphertext1 = 1d70170afcb2dc4c93f2f869d87ccd2b6fbaf52e07e6c3b13d2f41bf98
ciphertext2 = 1c483633d883ef599ae2d3738e29d47749f1a93178bbc88f001578f082

Решение:
1.Дано:
ciphertext1 — зашифрованное сообщение
ciphertext2 — второе зашифрованное сообщение
plaintext1 = "Embracing the joy of learning" — известный открытый текст
Оба шифротекста зашифрованы одним и тем же ключом
Так как длины совпадают => фразы зашифрованы одним и тем же ключом

2.Математическая модель
При XOR-шифровании:
```
  C = P ⊕ K
```
где C — шифротекст, P — открытый текст, K — ключ, ⊕ — побитовое XOR

Для двух сообщений, зашифрованных одним ключом:
```
  C1 = P1 ⊕ K
  C2 = P2 ⊕ K
```
Вывод ключа
```
  K = P1 ⊕ C1
```

Расшифровка второго сообщения
```
  P2 = C2 ⊕ K = C2 ⊕ P1 ⊕ C1
```

3.Скрипт для решения задачи:
```python
  # Исходные данные
  plaintext1 = "Embracing the joy of learning"
  ciphertext1_hex = "1d70170afcb2dc4c93f2f869d87ccd2b6fbaf52e07e6c3b13d2f41bf98"
  ciphertext2_hex = "1c483633d883ef599ae2d3738e29d47749f1a93178bbc88f001578f082"
  
  # Преобразуем hex-строки в байты
  c1 = bytes.fromhex(ciphertext1_hex)
  c2 = bytes.fromhex(ciphertext2_hex)
  p1 = plaintext1.encode('ascii')
  
  # Шаг 1: Вычисляем ключ через XOR первого открытого текста и первого шифротекста
  key = bytes([p1[i] ^ c1[i] for i in range(len(p1))])
  
  # Шаг 2: Расшифровываем второе сообщение
  p2 = bytes([c2[i] ^ key[i] for i in range(len(c2))])
  
  print(f"Key (hex): {key.hex()}")
  print(f"Flag: {p2.decode('ascii')}")
```

```python
  Key (hex): 581d75789dd1b522f4d28c01bd5ca744169a9a48278aa6d04f4128d1ff
  Flag: DUCKERZ{n0_r3us3_k3y_1n_OTP!}
```
