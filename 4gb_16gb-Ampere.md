## 4gb vram, 16gb ram

MiniCPM5-15B-A2.5B На данный момент лучшая локальная модель, что можно запустить на 4gb vram.\
Я ожидал что её разнесет, как Mellium2, но к своему удивлению обнаружил что эта модель даже неплохо пользуется инструментами и проявляет нормальные эффорты в выполнении задач.
Речи о полноценной локальной работе не идет, но отдельные задачи уже сейчас вероятно можно давать этой модели.
Я не пробовал её в каких то реальных условиях (Мне просто нет надобности), просто прогонял пару своих дефолтных проверочных тасков. Альтернатив особо нет в любом случае:
gemma4-e4b, qwen3-9b/bonsai-9b сильно страдают от разных проблем и просто устарели. Mellium2 мусор. А MiniCPM5 это свежая экспертная модель.
```
Основная ветка llama.cpp
MiniCPM5-15B-A2.5B-IQ4_XS
-ub 256, --moe-cache-mib 1500
64000 context kv q8q4
150t/s чтение
25t/s ризонинг
```
or
```
--moe-cache-mib 1500
100000 context
20t/s ризонинг
```
## 16gb vram Ampere, 32gb ram
(С ужимками вполне применимо и для 12gb и возможно даже 8gb)
```
llamAmpere - Форк llama.cpp под архитектуру 30ых карт с улучшениями для mtp
qwen4-35b-a3b-GSQ-RCO-IQ3_XXS + MTP (Зрение тоже легко втолкать)
-lm none --lazy-mode on -ot per_layer_token_embd=CPU
--spec-type draft-mtp --spec-draft-type-k tq6_0 --spec-draft-type-v tq6_0 --spec-draft-window 0 --spec-draft-n-max 2 --spec-draft-n-max 5 --spec-moe-keep 1 --spec-draft-vocab-map auto --spec-mb-mtp
-ub 2048, --moe-cache-mib 9750 --moe-prefetch 1
262144 context kv tq6_0 tq6_0\
2000t/s чтение
100t/s ризонинг
130t/s средняя скорость генерации за счет пиков до 160t/s
```
or
```
--moe-cache-mib 7000
500000 context
80t/s ризонинг
```
or
```
--moe-cache-mib 1500
1000000 context
65t/s ризонин
```
