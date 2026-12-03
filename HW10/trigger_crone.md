**Триггеры**

1. BEFORE ROW

Триггер 1 (NEW): Валидация оценки

Создать триггер на таблицу Enrollment (событие INSERT или UPDATE). Он должен проверять поле NEW.grade. Если передается оценка больше 5 или меньше 2, триггер должен автоматически исправлять её: если больше 5 — ставит 5, если меньше 2 — ставит 2.

```
CREATE FUNCTION grade_fix_trigger_function() RETURNS TRIGGER AS $$
BEGIN 
    IF NEW.grade < 2 THEN NEW.grade := 2;
    ELSIF NEW.grade > 5 THEN NEW.grade := 5;
	END IF;

	RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER grade_fix_trigger 
BEFORE INSERT OR UPDATE ON enrollment 
FOR EACH ROW 
EXECUTE FUNCTION grade_fix_trigger_function();
```

Триггер 2 (OLD и NEW): Запрет на изменение дедлайна

Создать триггер на таблицу Assignment (событие UPDATE). Если кто-то пытается изменить дату дедлайна (due_date), триггер должен выбросить ошибку: RAISE EXCEPTION 'Дедлайн нельзя переносить! Старый: %, Новый: %', OLD.due_date, NEW.due_date;.

```
CREATE FUNCTION due_date_change_trigger_function() RETURNS TRIGGER AS $$
BEGIN 
	IF OLD.due_date IS NOT NULL AND NEW.due_date != OLD.due_date 
		THEN RAISE EXCEPTION 'Дедлайн нельзя переносить! Старый: %, Новый: %', OLD.due_date, NEW.due_date;
	END IF;
	RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER due_date_change_trigger 
BEFORE UPDATE
ON assignment 
FOR EACH ROW
EXECUTE FUNCTION due_date_change_trigger_function();
```

2. AFTER ROW 

Триггер 3 (OLD): Логирование удаления

Создать триггер на таблицу Student (событие DELETE). После того как студент удален, триггер должен вывести в консоль RAISE NOTICE 'Из базы удален студент: % %', OLD.first_name, OLD.last_name;

```
CREATE OR REPLACE FUNCTION student_delete_trigger_function() RETURNS TRIGGER AS $$
BEGIN 
	RAISE NOTICE 'Из базы удален студент: % %', OLD.first_name, OLD.last_name;
	RETURN OLD;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER student_delete_trigger 
AFTER DELETE ON student 
FOR EACH ROW
EXECUTE FUNCTION student_delete_trigger_function();
```

Триггер 4 (NEW): Логирование смены преподавателя

Создать триггер на таблицу Course (событие UPDATE). Если поле instructor_id изменилось, вывести уведомление: 'Курс "%" сменил преподавателя с ID % на ID %'

```
CREATE OR REPLACE FUNCTION course_update_trigger_function() RETURNS TRIGGER AS $$
BEGIN 
	IF OLD.instructor_id != NEW.instructor_id THEN 
	RAISE NOTICE 'Курс "%" сменил преподавателя с ID % на ID %', NEW.title, OLD.instructor_id, NEW.instructor_id;
	END IF;
	RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER course_update_trigger 
AFTER UPDATE ON course
FOR EACH ROW
EXECUTE FUNCTION course_update_trigger_function();
```

3. STATEMENT LEVEL

Триггер 5 (AFTER STATEMENT): Уведомление о наборе студентов

Создать триггер на таблицу Student (событие INSERT, уровень STATEMENT). Он должен просто выводить сообщение: RAISE NOTICE 'Была выполнена операция добавления новых студентов (возможно, массовая).';.

```
CREATE OR REPLACE FUNCTION insert_student_trigger_function() RETURNS TRIGGER AS $$
BEGIN
	RAISE NOTICE 'Была выполнена операция добавления новых студентов (возможно, массовая).';
	RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER insert_student_trigger 
AFTER INSERT ON student
FOR EACH STATEMENT
EXECUTE FUNCTION insert_student_trigger_function();
```

Триггер 6 (BEFORE STATEMENT): Защита от массового удаления

Создать триггер на таблицу Enrollment (событие TRUNCATE или DELETE, уровень STATEMENT). Если кто-то пытается очистить таблицу, триггер должен прервать операцию и выдать ошибку: RAISE EXCEPTION 'Массовое удаление записей запрещено политикой безопасности!';

```
CREATE OR REPLACE FUNCTION delete_enrollment_trigger_function() RETURNS TRIGGER AS $$
BEGIN 
	RAISE EXCEPTION 'Массовое удаление записей запрещено политикой безопасности!';
	RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER delete_enrollment_trigger
BEFORE DELETE OR TRUNCATE ON enrollment
FOR EACH STATEMENT
EXECUTE FUNCTION delete_enrollment_trigger_function();
```

**Отображение списка триггеров**

Написать запрос к таблице information_schema.triggers. Вывести три колонки: trigger_name, event_object_table и event_manipulation. Отфильтровать только те, что находятся в схеме public.

![Результат](results/2.png)

**Кроны (pg_cron)**

Крон 1: Срабатывает каждый день в полночь. Удаляет записи из Assignment, где due_date в прошлом.

```
SELECT cron.schedule(
	'delete_past_assignment',
	'0 0 * * *',
	'DELETE FROM assignment WHERE due_date < CURRENT_DATE '
);
```

![Результат](results/3.1.png)

Крон 2: Срабатывает каждый час. Обновляет Enrollment, ставя оценку 3 там, где grade IS NULL.

```
SELECT cron.schedule(
	'grade_update_enrollment',
	'0 * * * *',
	'UPDATE enrollment SET grade = 3 WHERE grade IS NULL'
);
```

![Результат](results/3.2.png)

Крон 3: Срабатывает каждый понедельник в 09:00 (0 9 * * 1). Обновляет название курса, добавляя [АРХИВ], если на него записано 0 студентов.

```
SELECT cron.schedule(
	'course_title_update',
	'0 9 * * 1',
	$$
	UPDATE course SET title = title || ' [АРХИВ]'
	WHERE NOT EXISTS (
		SELECT 1 FROM enrollment e WHERE e.course_id = course.id
	);
	$$
);
```

![Результат](results/3.3.png)

Запрос 3.1: Вывести все джобы из таблицы cron.job (колонки jobid, schedule, command).

```
SELECT jobid, schedule, command FROM cron.job
```

![Результат](results/3.4.1.png)

Запрос 3.2: Вывести историю из cron.job_run_details (колонки jobid, status, return_message).

```
SELECT jobid, status, return_message FROM cron.job_run_details
```

![Результат](results/3.4.2.png)