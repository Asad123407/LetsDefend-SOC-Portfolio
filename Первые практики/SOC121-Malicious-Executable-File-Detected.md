# Пятое расследование — SOC121

**Дата практики:** 25 декабря 2026 года  
**Платформа:** LetsDefend  
**Event ID:** 53  
**Правило:** SOC121 — Proxy - Malicious Executable File Detected  
**Время события:** 7 февраля 2021 года, 12:19:41 (UTC+3)  
**Серьёзность:** Medium  
**Тип:** Proxy  
**Роль:** Security Analyst  
**Сложность:** Beginner  
**Результат LetsDefend:** True Positive  
**Playbook Score:** 5/10 (50%)

---

## 1. Краткое описание

LetsDefend обнаружил попытку обращения к исполняемому файлу `pianificazione.exe` на домене `gavrilobtcapikey2884238984928.netsons.org`. Proxy указал действие **Blocked**.

В ходе расследования URL и IP проверялись через VirusTotal, а связанные сетевые и файловые сведения изучались в разделе Behavior. Дополнительно была найдена запись в Log Management, после чего хост был успешно помещён в containment через Endpoint Security.

## 2. Технические артефакты

| Тип | Артефакт | Результат / комментарий |
|---|---|---|
| URL | `http://gavrilobtcapikey2884238984928.netsons.org/pianificazione.exe` | VirusTotal: 2/93. |
| Domain | `gavrilobtcapikey2884238984928.netsons.org` | First Submission URL: 2021-02-02 23:44:58 UTC. Категории нескольких сервисов: Information Technology; это не самостоятельное доказательство вредоносности. |
| IPv4 | `89.40.172.121` | Destination IP; VirusTotal: 1/92, категория Phishing у одного из источников. |
| File | `b7334fd40969e665d891aa75b06d29b7.virus` | Win32 EXE; VirusTotal: 57/70; First Submission: 2021-02-03 17:30:22 UTC. |
| SHA-256 | `395009279e267a23a2893f8c2f3d2243c4fea3d6b2e236e6c7c4c2e067b55989` | Хеш файла из VirusTotal. |
| TCP | `89.40.172.121:80` | IP Traffic в Behavior исследуемого файла; совпадает с Destination IP алерта. |
| TCP | `142.250.73.206:80` | Второй IP, показанный в IP Traffic. Его роль в инциденте не установлена. |
| MD5 | `8b88ebbb05a0e56b7dcc708498c02b3e` | Parent Process MD5 из записи Log Management; относится к родительскому процессу, а не к скачиваемому EXE. |

### Files Dropped

В Behavior образца VirusTotal также отображались многочисленные dropped EXE-файлы, в том числе:

- `C:\bbhxn.exe`
- `C:\bbjjbxd.exe`
- `C:\bbnxvdb.exe`
- `C:\bdfhfp.exe`
- `C:\bdhnph.exe`
- `C:\bdnnvh.exe`
- `C:\bdvdd.exe`
- `C:\bfrfp.exe`
- `C:\bftnjl.exe`
- `C:\bfxdfd.exe`

Это поведение sandbox-образца. Оно не доказывает, что эти файлы были созданы на SusieHost.

## 3. Log Management

Найдена одна запись, связанная с запрошенным URL:

| Поле | Значение |
|---|---|
| Timestamp | `2021-02-07 20:32:28` |
| Request Method | GET |
| Request URL | `http://gavrilobtcapikey2884238984928.netsons.org/pianificazione.exe` |
| Parent Process | `explorer.exe` |
| Process | `chrome.exe` |
| Parent Process MD5 | `8b88ebbb05a0e56b7dcc708498c02b3e` |
| Device Action | Blocked |

Других связанных записей в выполненном поиске не найдено.

**Важное различие:** запись подтверждает попытку HTTP GET-запроса, но действие **Blocked** не подтверждает успешный доступ или загрузку файла.

## 4. Результат Playbook и ошибка анализа

Вопрос:

**Has Anyone Accessed IP/URL/Domain?**

- Мой ответ: **Accessed**
- Правильный ответ: **Not Accessed**

Я ошибочно приравнял наличие GET-запроса к успешному доступу. На самом деле запись Log Management показывала, что запрос был заблокирован. Поэтому подтверждения успешного доступа к URL не было.

Для вопроса **Analyze URL Address** был выбран ответ **Malicious**.

Итоговый Playbook Score — **5/10 (50%)**.

## 5. Containment

Хост `SusieHost` был успешно помещён в состояние **Contained** через Endpoint Security.

## 6. Итоговый анализ

**Вердикт LetsDefend: True Positive.**

Срабатывание соответствует подозрительной попытке загрузки исполняемого файла. Дополнительную поддержку подозрению дают результаты VirusTotal для URL, IP и связанного с IP файла, а также совпадение IP в сетевом поведении этого файла.

При этом необходимо учитывать ограничения:

- Связь файла из раздела Communicating Files с IP не доказывает, что это именно `pianificazione.exe`.
- Не доказано, что данный файл был успешно загружен или запущен на SusieHost.
- Dropped Files относятся к поведению анализируемого образца в sandbox, а не к подтверждённым файлам на компьютере пользователя.
- В Log Management подтверждена попытка запроса, которая была заблокирована; успешный доступ не подтверждён.

## 7. Уроки

- Отличать попытку соединения от успешного доступа.
- Учитывать действие Proxy/EDR при интерпретации сетевых событий.
- Не приписывать sandbox-файлы реальному хосту без endpoint-доказательств.
- Сопоставлять артефакты по IP и времени, но не считать корреляцию доказательством идентичности файлов.
- Фиксировать ошибки Playbook и использовать их для улучшения процесса расследования.

---

**Примечание:** это учебное расследование на LetsDefend, а не реальный инцидент из производственной инфраструктуры.
