# Python for Mobile Robotics

Past exam materials and reference assignments for **Python for Mobile Robotics** (M.Sc. Mobile Robotics — University of Bonn).

---

## 📂 Included Files

| File | Description |
| :--- | :--- |
| [`python_first_mid.pdf`](./python_first_mid.pdf) | **First Midterm Exam** memory protocol (**WS 2026/27**, **25% weightage**) |
| [`assignment_1_task.pdf`](./assignment_1_task.pdf) | **Assignment 1** task sheet (*Animal Shelter* OOP exercise) |

---

## 📝 Exam Overview (`python_first_mid.pdf`)

* **Semester**: Winter Semester 2026/27 (`WS 2026/2027`)
* **Weightage**: 25% of the course grade
* **Exam Source**: The first midterm exam was based directly on **Assignment 1** (`assignment_1_task.pdf`).

### Question Breakdown

* **Part (a) — `Animal` Base Class**
  * **`(a)` `__init__(self, species, name, age, medication)`**: Initialize the instance variables.
  * **`(a.2)` `print_info(self)`**: Identify and fix errors in the print formatting.
  * **`(a.3)` `print_medication(self)`**: Identify and correct bugs in checking `self.medication`, iterating over medication items, and printing the enumerated medication plan (or `"no medication needed"`).
* **Part (b.1) — Subclasses `Cat(Animal)` & `Dog(Animal)`**
  * Complete the subclass implementations (`__init__` and `make_sound`).
  * Identify missing elements in the constructor parameters (e.g., missing `self` in `Dog.__init__`, default arguments for unknown `age` / empty `medication` dictionary, and calling the parent `__init__`).
* **Part (c.1) — `Shelter` Class**
  * Implement `__init__(self, *args)` to store an arbitrary number of animal objects.
  * Implement `introduce(self, **options)` to print each animal's sound and optionally invoke `print_medication()` and/or `print_info()` based on keyword arguments (`meds`, `info`).
* **Part (d) — Object Instantiation**
  * Create instances of each animal class and pass them to `Shelter` according to the Assignment 1 specification.
* **Part (e) — Calling `Shelter.introduce()`**
  * Demonstrate the three required calls:
    1. `shelter.introduce()`
    2. `shelter.introduce(info=True)`
    3. `shelter.introduce(info=True, meds=True)`

---

## 📌 Reference Assignment (`assignment_1_task.pdf`)

Assignment 1 asks students to build an Object-Oriented Python program for an animal shelter covering:
* Class design & inheritance (`Animal` base class with species subclasses)
* Default parameter values (`age` unknown fallback, `{}` for medications) and `super().__init__(...)`
* Enumerated dictionary output for medications and doses
* Variable-length positional and keyword arguments (`*args` and `**kwargs`) in `Shelter`
