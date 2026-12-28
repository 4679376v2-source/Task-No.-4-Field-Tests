class Mentor:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname
        self.courses_attached = []

    def __str__(self):
        return f'Имя: {self.name}\nФамилия: {self.surname}'


class Lecturer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)
        self.grades = {}

    def _average_grade(self):
        all_grades = [grade for grades in self.grades.values() for grade in grades]
        if not all_grades:
            return 0
        return round(sum(all_grades) / len(all_grades), 1)

    def __str__(self):
        return f'{super().__str__()}\nСредняя оценка за лекции: {self._average_grade()}'

    def __eq__(self, other):
        if isinstance(other, Lecturer):
            return self._average_grade() == other._average_grade()
        return NotImplemented

    def __lt__(self, other):
        if isinstance(other, Lecturer):
            return self._average_grade() < other._average_grade()
        return NotImplemented

    def __gt__(self, other):
        if isinstance(other, Lecturer):
            return self._average_grade() > other._average_grade()
        return NotImplemented


class Reviewer(Mentor):
    def rate_hw(self, student, course, grade):
        if (
            isinstance(student, Student)
            and course in self.courses_attached
            and course in student.courses_in_progress
            and isinstance(grade, int)
            and 1 <= grade <= 10
        ):
            student.grades.setdefault(course, []).append(grade)
        else:
            raise ValueError('Ошибка')

    def __str__(self):
        return super().__str__()


class Student:
    def __init__(self, name, surname, gender):
        self.name = name
        self.surname = surname
        self.gender = gender
        self.finished_courses = []
        self.courses_in_progress = []
        self.grades = {}

    def rate_lecture(self, lecturer, course, grade):
        if (
            isinstance(lecturer, Lecturer)
            and course in self.courses_in_progress
            and course in lecturer.courses_attached
            and isinstance(grade, int)
            and 1 <= grade <= 10
        ):
            lecturer.grades.setdefault(course, []).append(grade)
        else:
            raise ValueError('Ошибка')

    def _average_grade(self):
        all_grades = [grade for grades in self.grades.values() for grade in grades]
        if not all_grades:
            return 0
        return round(sum(all_grades) / len(all_grades), 1)

    def __str__(self):
        courses_in_progress = ', '.join(self.courses_in_progress)
        finished_courses = ', '.join(self.finished_courses)
        return (
            f'Имя: {self.name}\n'
            f'Фамилия: {self.surname}\n'
            f'Средняя оценка за домашние задания: {self._average_grade()}\n'
            f'Курсы в процессе изучения: {courses_in_progress}\n'
            f'Завершенные курсы: {finished_courses}'
        )

    def __eq__(self, other):
        if isinstance(other, Student):
            return self._average_grade() == other._average_grade()
        return NotImplemented

    def __lt__(self, other):
        if isinstance(other, Student):
            return self._average_grade() < other._average_grade()
        return NotImplemented

    def __gt__(self, other):
        if isinstance(other, Student):
            return self._average_grade() > other._average_grade()
        return NotImplemented


# --- Функции для подсчёта средних оценок (Задание 4) ---

def average_hw_by_course(students, course):
    """Средняя оценка за домашние задания по всем студентам в рамках курса."""
    all_grades = []
    for student in students:
        if isinstance(student, Student) and course in student.grades:
            all_grades.extend(student.grades[course])
    if not all_grades:
        return 0
    return round(sum(all_grades) / len(all_grades), 1)


def average_lectures_by_course(lecturers, course):
    """Средняя оценка за лекции всех лекторов в рамках курса."""
    all_grades = []
    for lecturer in lecturers:
        if isinstance(lecturer, Lecturer) and course in lecturer.grades:
            all_grades.extend(lecturer.grades[course])
    if not all_grades:
        return 0
    return round(sum(all_grades) / len(all_grades), 1)


# --- Полевые испытания (Задание 4) ---

# 1. Создаём по 2 экземпляра каждого класса
mentor_1 = Mentor('Сергей', 'Сергеев')
mentor_2 = Mentor('Анна', 'Антонова')

lecturer_1 = Lecturer('Иван', 'Иванов')
lecturer_2 = Lecturer('Мария', 'Петрова')

reviewer_1 = Reviewer('Пётр', 'Петров')
reviewer_2 = Reviewer('Елена', 'Смирнова')

student_1 = Student('Ольга', 'Алёхина', 'Ж')
student_2 = Student('Дмитрий', 'Соколов', 'М')

# 2. Прикрепляем курсы
lecturer_1.courses_attached += ['Python', 'Git']
lecturer_2.courses_attached += ['Python', 'Java']

reviewer_1.courses_attached += ['Python', 'Git']
reviewer_2.courses_attached += ['Python', 'Java']

student_1.courses_in_progress += ['Python', 'Git']
student_1.finished_courses += ['Введение в программирование']

student_2.courses_in_progress += ['Python', 'Java']
student_2.finished_courses += ['Основы ООП']

# 3. Вызываем методы выставления оценок
# Ревьюеры выставляют оценки студентам за ДЗ
reviewer_1.rate_hw(student_1, 'Python', 9)
reviewer_1.rate_hw(student_1, 'Git', 8)
reviewer_1.rate_hw(student_2, 'Python', 10)

reviewer_2.rate_hw(student_2, 'Java', 7)
reviewer_2.rate_hw(student_2, 'Python', 8)

# Студенты выставляют оценки лекторам за лекции
student_1.rate_lecture(lecturer_1, 'Python', 10)
student_1.rate_lecture(lecturer_1, 'Git', 9)
student_1.rate_lecture(lecturer_2, 'Python', 8)

student_2.rate_lecture(lecturer_1, 'Python', 7)
student_2.rate_lecture(lecturer_2, 'Python', 9)
student_2.rate_lecture(lecturer_2, 'Java', 8)

# 4. Проверяем __str__ для всех классов
print('=== Проверка __str__ ===')
for obj in [mentor_1, mentor_2, lecturer_1, lecturer_2,
            reviewer_1, reviewer_2, student_1, student_2]:
    print(obj)
    print('-' * 30)

# 5. Проверяем операторы сравнения
print('=== Проверка сравнений ===')
print('lecturer_1 > lecturer_2:', lecturer_1 > lecturer_2)
print('lecturer_1 == lecturer_2:', lecturer_1 == lecturer_2)
print('student_1 > student_2:', student_1 > student_2)
print('student_1 < student_2:', student_1 < student_2)

# 6. Проверяем функции подсчёта средних оценок по курсам
print('\n=== Средние оценки по курсам ===')
students_list = [student_1, student_2]
lecturers_list = [lecturer_1, lecturer_2]

print('Средняя оценка за ДЗ по Python:', average_hw_by_course(students_list, 'Python'))
print('Средняя оценка за ДЗ по Git:', average_hw_by_course(students_list, 'Git'))
print('Средняя оценка за лекции по Python:', average_lectures_by_course(lecturers_list, 'Python'))
print('Средняя оценка за лекции по Java:', average_lectures_by_course(lecturers_list, 'Java'))