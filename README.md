<div align="center">

# 📝 Exam Rank 03

**My solutions for the 42 Exam Rank 03: `ft_printf` and `get_next_line`.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)

</div>

---

## 📖 About

In Exam Rank 03 you get one of two subjects at random and must write it from memory, alone, under time pressure, with no internet. Both are simplified versions of earlier common-core projects.

| Subject | Description |
|---|---|
| [`ft_printf`](./ft_printf) | A minimal `printf` handling `%s`, `%d` and `%x` (plus `%c` and `%%` in my version) |
| [`get_next_line`](./get_next_line) | Return the next line from a file descriptor, using `BUFFER_SIZE` |

Each solution fits in a **single `.c` file**, as the exam requires.

## 🚀 Test it

```bash
# ft_printf
cd ft_printf
cc -Wall -Wextra -Werror ft_printf.c your_main.c && ./a.out

# get_next_line
cd get_next_line
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 get_next_line.c your_main.c && ./a.out
```

## 💡 Exam tips

- Practice writing each one from scratch until you can do it in **under 30 minutes**.
- Test `get_next_line` with `BUFFER_SIZE=1` and a very large value.
- Check edge cases: `NULL` strings, `INT_MIN`, empty files, files without a final `\n`.

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
