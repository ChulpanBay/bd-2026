1. Процедуры 

1.1. Создать процедуру add_new_student, которая принимает first_name, last_name и email и добавляет нового студента в таблицу.

```
CREATE OR REPLACE PROCEDURE add_new_student(
first_name_n VARCHAR(50),
last_name_n VARCHAR(50),
email_n VARCHAR(50)
)
LANGUAGE plpgsql
AS $$
BEGIN 
INSERT INTO student (first_name, last_name, email) 
VALUES (first_name_n, last_name_n, email_n);
END;
$$;
```

1.2. Создать процедуру enroll_student, которая принимает student_id, course_id и ставит студенту оценку NULL (просто создает запись в Enrollment).

```
CREATE OR REPLACE PROCEDURE enroll_student(
student_id_n INT,
course_id_n INT
)
LANGUAGE plpgsql
AS $$
BEGIN 
INSERT INTO enrollment (student_id, course_id, grade)
VALUES (student_id_n, course_id_n, NULL);
END;
$$;
```

1.3. Создать процедуру delete_bad_grades, которая удаляет из таблицы Enrollment все записи с оценкой 2 (неудовлетворительно).

```
CREATE OR REPLACE PROCEDURE delete_bad_grades(
)
LANGUAGE plpgsql
AS $$
BEGIN 
DELETE FROM enrollment WHERE grade = 2;
END;
$$;
```

1.4. Написать запрос, который выведет список всех созданных процедур (подсказка: смотри системную таблицу pg_proc или information_schema.routines).

```
SELECT routine_name, routine_type
FROM information_schema.routines
WHERE routine_type = 'PROCEDURE' AND routine_schema = 'public';
```

![Результат](results/1.4.png)

2. Функции. Функции с переменными. Запрос просмотра.
Функция (FUNCTION) возвращает какое-то значение через RETURN.

2.1. get_total_students() — возвращает общее количество студентов.

```
CREATE OR REPLACE FUNCTION get_total_students() 
RETURNS INT 
LANGUAGE plpgsql 
AS $$
BEGIN 
	RETURN (SELECT COUNT(id) FROM student);
END;
$$;
```

2.2. get_max_grade() — возвращает самую высокую оценку из всей таблицы Enrollment.

```
CREATE OR REPLACE FUNCTION get_max_grade() 
RETURNS INT 
LANGUAGE plpgsql 
AS $$
BEGIN 
	RETURN (SELECT MAX(grade) FROM enrollment);
END;
$$;
```

2.3. get_instructor_count() — возвращает количество преподавателей.

```
CREATE OR REPLACE FUNCTION get_instructor_count() 
RETURNS INT 
LANGUAGE plpgsql 
AS $$
BEGIN 
	RETURN (SELECT COUNT(id) FROM instructor);
END;
$$;
```

2.4. get_student_email(p_id INT) — принимает ID студента и возвращает его email.

```
CREATE OR REPLACE FUNCTION get_student_email(p_id INT) 
RETURNS VARCHAR(50)
LANGUAGE plpgsql 
AS $$
BEGIN 
	RETURN (SELECT email FROM student WHERE id = p_id);
END;
$$;
```

2.5. get_course_avg_grade(p_course_id INT) — принимает ID курса и возвращает средний балл по нему.

```
CREATE OR REPLACE FUNCTION get_course_avg_grade(p_course_id INT) 
RETURNS NUMERIC
LANGUAGE plpgsql 
AS $$
BEGIN 
	RETURN (SELECT AVG(grade) FROM enrollment WHERE course_id = p_course_id);
END;
$$;
```

2.6. check_student_exists(p_email VARCHAR) — принимает email и возвращает TRUE, если студент с таким email есть, и FALSE, если нет.

```
CREATE OR REPLACE FUNCTION check_student_exists(p_email VARCHAR) 
RETURNS BOOLEAN
LANGUAGE plpgsql 
AS $$
BEGIN 
	RETURN EXISTS (SELECT 1 FROM student WHERE email = p_email);
END;
$$;
```

2.7. Написать запрос, который выведет список всех функций.

```
SELECT routine_name, routine_type
FROM information_schema.routines
WHERE routine_type = 'FUNCTION' AND routine_schema = 'public';
```

![Результат](results/2.7.png)

3. Блок DO 

3.1. Посчитать общее количество студентов и курсов, и вывести это в консоль.

```
DO $$
DECLARE
v_students INT;
v_courses INT;
BEGIN 
SELECT COUNT(*) INTO v_students FROM student;
SELECT COUNT(*) INTO v_courses FROM course;
RAISE NOTICE 'В системе зарегистрировано % студентов и % курсов.', v_students, v_courses;
END $$;
```

4. IF 

4.1. Написать процедуру или функцию, которая принимает student_id. Если у студента есть хотя бы одна запись в Enrollment (он записан на курсы), вернуть 'Студент активен', иначе 'Студент не записан ни на один курс'.

```
CREATE OR REPLACE FUNCTION get_student_status(p_student_id INT) 
RETURNS VARCHAR
LANGUAGE plpgsql 
AS $$
DECLARE
    v_count INT;
BEGIN 
	SELECT COUNT(*) INTO v_count FROM enrollment WHERE student_id = p_student_id;
	IF v_count > 0 THEN
	RETURN 'Студент активен';
	ELSE 
	RETURN 'Студент не записан ни на один курс';
	END IF;
END;
$$;
```

5. CASE 

5.1. Задание: Создать функцию get_grade_text(p_grade INT), которая принимает числовую оценку (2, 3, 4, 5) и возвращает её текстовое описание:
5 -> 'Отлично'
4 -> 'Хорошо'
3 -> 'Удовлетворительно'
2 -> 'Неудовлетворительно'
В остальных случаях -> 'Неизвестная оценка'

```
CREATE OR REPLACE FUNCTION get_grade_text(p_grade INT) 
RETURNS VARCHAR
LANGUAGE plpgsql 
AS $$
BEGIN 
	CASE 
	WHEN p_grade = 5 THEN RETURN 'Отлично';
    WHEN p_grade = 4 THEN RETURN 'Хорошо';
	WHEN p_grade = 3 THEN RETURN 'Удовлетворительно';
	WHEN p_grade = 2 THEN RETURN 'Неудовлетворительно';
	ELSE RETURN 'Неизвестная оценка';
	END CASE;
END;
$$;
```

6. WHILE

6.1. Используя цикл WHILE, автоматически добавить 3 новых студентов в таблицу с именами Тест1, Тест2, Тест3 и уникальными email

```
DO $$
DECLARE 
counter INT := 1;
BEGIN 
	WHILE counter <= 3 LOOP
	INSERT INTO student (first_name, last_name, email)
	VALUES (
	'Тест' || counter, 
    'Тестов', 
    'test_gen_' || counter || '@mail.ru'
	);
	RAISE NOTICE 'Успешно добавлен студент номер %', counter;
	counter := counter + 1;
	END LOOP;
END $$;
```

7. EXCEPTION 

7.1. Создать процедуру, которая пытается добавить в Student email, который уже есть в базе. Внутри процедуры добавь блок EXCEPTION WHEN unique_violation THEN ..., который перехватит ошибку дубликата и выведет RAISE NOTICE 'Студент с таким email уже существует, вставка отменена'.

```
CREATE OR REPLACE PROCEDURE add_new_student(
)
LANGUAGE plpgsql
AS $$
BEGIN 
INSERT INTO student (first_name, last_name, email) 
SELECT first_name, last_name, email FROM student LIMIT 1;
EXCEPTION WHEN unique_violation THEN 
RAISE NOTICE 'Студент с таким email уже существует, вставка отменена';
END;
$$;
```

8. RAISE 

8.1. Создать функцию, которая проверяет, что оценка находится в диапазоне от 2 до 5. Если в функцию передали 0 или 99, она должна выбросить исключение: RAISE EXCEPTION 'Оценка % некорректна. Допустимо от 2 до 5', p_grade;.

```
CREATE OR REPLACE FUNCTION validate_grade(p_grade INT)
RETURNS VARCHAR
LANGUAGE plpgsql
AS $$
BEGIN 
	IF p_grade < 2 OR p_grade > 5 THEN
		RAISE EXCEPTION 'Оценка % некорректна. Допустимо от 2 до 5', p_grade;
	END IF;
	RETURN 'Оценка корректна';
END &&;
```