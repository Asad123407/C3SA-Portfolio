# Практика 02 — Самостоятельные расследования SOC

сперва взял алерт 
Сиверити: Высокий
Сложность: Легко
Дата закрытия: 2026-12-31T10:44:40.433614+03:00
НАЗВАНИЕ ПРАВИЛА: SOC210 — Обнаружена возможная атака методом Брут Форс (перебор паролей) в VPN
Эвент ID: 162
Тип: Брут Форс
Playbook Score: 15 (100% success rate)
Роль: Аналитик по Безопасности
----------------------------------------------------------------------------------------------------------------------------------------------------------------------

Ticket: SOC210 - Possible Brute Force Detected on VPN
MITRE ATT&CK: T1133   T1110
L1 Note: I checked the authentication logs and saw many login failures from the same IP address. It was also detected that the same IP address was attempting to login for different users. Successful login looks suspicious after these failed login attempts.
Username: mane@letsdefend.io
Source Address: 37.19.221.229
Destination Address: 33.33.33.33
Alert Trigger Reason: A successful VPN login was detected shortly after failed login attempts from the same source IP address
Destination Hostname: Mane
----------------------------------------------------------------------------------------------------------------------------------------------------------------------
Сперва я проверил IP адресс (соурс) через Virus Total там было чисто все зеленный и релейшонс тоже чисто без никаких подозрении, затем проверил через AbuseIPDB там тоже было более менее нормальной но коментарии намекали на DoS атак и Бот нетов, затем продолжал по плэйбуку проверил лог менеджмент на соурс адрес тама были 9 попыток входа из которых успешно было последняя все логи были записанны через Firewallом все попытки с адреса 37.19.221.229 на адрес  33.33.33.33, первые попытки были неуспешными после злоумышленник нашел логин и начал перебирать пароль после 3-4 ошибок он успешно вошел в акаунт, после этого я по плэйбуку изолировал машину. После сднлал Тру Позитив и все
