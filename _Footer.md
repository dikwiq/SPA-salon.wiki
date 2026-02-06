#  Цель

#  Задачи, необходимые для достижения поставленной цели
* Выявление потребностей пользователей (администратора, мастеров и клиентов СПА-салона) и определение функций, необходимых для эффективной работы с системой записи, кабинетами и услугами;
* Проектирование структуры базы данных для хранения информации о пользователях, мастерах, услугах, кабинетах, записях и платежах;
* Разработка программного кода приложения, обеспечивающего регистрацию и авторизацию пользователей, создание, редактирование и удаление записей, а также управление мастерами, услугами и кабинетами;
* Тестирование приложения на различных версиях операционной системы Windows и на разных конфигурациях оборудования;
* Выявление, анализ и устранение ошибок, сбоев и некорректной работы приложения в процессе отладки.
# 
## [Техническое задание.docx](https://github.com/user-attachments/files/25128652/default.docx)
# 
#  Требования
##  Функциональные требования
### Система должна обеспечивать: Для администратора:
* Управление мастерами и изменение статуса их занятости;
* Управление услугами и прайс-листом;
* Управление кабинетами и расписанием их работы;
* Управление записями клиентов;
* Управление клиентской базой и историей посещений;
* Формирование финансовых отчетов;
* Авторизация в системе.
### Для мастера:
* Просмотр своего расписания;
* Отметка о выполнении процедур;
* Просмотр информации о клиентах;
* Авторизация в системе.
## Нефункциональные требования
* мгновенная реакция на действия пользователя без заметных задержек;
* отсутствие непредвиденных сбоев, аварийных завершений и потери данных при внезапном прекращении работы приложения;
* обеспечение конфиденциальности персональных данных пользователей через применение соответствующих мер безопасности;
* логичная организация элементов управления, понятная навигация и минимальная потребность в обучении для работы с системой;
* оперативное получение и отображение необходимой информации без длительного ожидания загрузки.
# 
## [Описание прецендентов.docx](https://github.com/user-attachments/files/25129056/default.docx)

# Диаграмма вариантов использования
<img width="657" height="644" alt="диаграмма использования" src="https://github.com/user-attachments/assets/a65f9fb1-9836-4c89-971e-79d0ec0e5d5c" />

[Спецификация.docx](https://github.com/user-attachments/files/25138385/default.docx)

[Обоснование выбора стека технологий.docx](https://github.com/user-attachments/files/25138594/default.docx)


# Средства разработки
# Visual Studio
<img width="350" height="300" alt="Visual_Studio_Icon_2019 svg (1)" src="https://github.com/user-attachments/assets/7c776923-3c3a-42a9-9ae7-6cf9998be19e" />

# C#
<img width="350" height="300" alt="Logo_C_sharp svg" src="https://github.com/user-attachments/assets/83e640a3-e577-4426-b0b2-8e1fa53f7dce" />

# SQLite
<img width="340" height="109" alt="SQLite370 svg" src="https://github.com/user-attachments/assets/4987ba75-1ac3-4fff-842e-33e53ad252ae" />

# Draw.io
<img width="340" height="109" alt="drawio_logo_50px" src="https://github.com/user-attachments/assets/a135049e-2096-4a39-bea6-51a05b18dfdd" />

# Окна
## Окно авторизации
<img width="700" height="550" alt="авторизация" src="https://github.com/user-attachments/assets/6a1b1860-efef-4dc4-bbfe-dbbe07234795" />

## Главное окно
<img width="700" height="550" alt="главное окно" src="https://github.com/user-attachments/assets/8738ec92-2f52-4d7a-b4f5-4eedfb511551" />

## Окно управление услугами
<img width="700" height="550" alt="управление услугами" src="https://github.com/user-attachments/assets/544de492-9a79-4a52-a010-caa7d78e34ae" />

## Окно управление клиентами
<img width="700" height="550" alt="клиенты" src="https://github.com/user-attachments/assets/2d43df75-c259-4569-92fc-ddb4fe243976" />

## Окно расписание занятий 
<img width="700" height="550" alt="расписание" src="https://github.com/user-attachments/assets/0b502bf0-91c5-404a-afc9-380680381bd4" />

## Окно мастеров
<img width="700" height="550" alt="мастера" src="https://github.com/user-attachments/assets/8324b0b2-e0d6-48ff-9814-c23fb312d37b" />

## Окно кабинетов
<img width="700" height="550" alt="кабинеты" src="https://github.com/user-attachments/assets/ded98b4c-5911-4ee4-9d2d-55d4c45b23ab" /> 

## Окно отчёта финансов
<img width="700" height="550" alt="финансовый отчет" src="https://github.com/user-attachments/assets/7b1540bb-098e-4678-83f8-1e1831495783" />

# Модульное тестирование

## Модульное тестирование проводилось с помощью тест-кейсов.

## 1.Модуль: RoomsForm (Кабинеты и помещения)
<img width="644" height="655" alt="таблрасписание" src="https://github.com/user-attachments/assets/26bb04c1-59a7-4388-8f1e-190ef908c1f4" />

## 2.Модуль: ScheduleForm (Расписание занятий)
<img width="636" height="571" alt="занятия табл" src="https://github.com/user-attachments/assets/cea03196-1d23-4868-9022-45ebdb90c313" />

## 3.Модуль: MastersForm (Наши мастера) 
<img width="634" height="736" alt="мастератабл" src="https://github.com/user-attachments/assets/60b47faa-8e0b-493b-9282-463e35978ed6" />

## [Модульное тестирование.docx](https://github.com/user-attachments/files/25135640/default.docx)


# Интеграционное тестирование
<img width="650" height="410" alt="интеграционное тестирование" src="https://github.com/user-attachments/assets/500b31e2-592f-4e64-b481-f7142510a947" />

# Тестовые пути 
* Т1: 1-2-3-2
* Т2: 1-2-4-2
* Т3: 1-2-5-2
* Т4: 1-2-6-2
* Т5: 1-2-7-2
* Т6: 1-2-8-2
<img width="461" height="603" alt="тестовые пути1" src="https://github.com/user-attachments/assets/d561c313-61af-4064-9753-c61d40da406a" />


























