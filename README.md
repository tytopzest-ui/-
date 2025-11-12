# -
В этом коде мы с помощью пайтона решаем задачи с комбинаторикой 
import math
import tkinter as tk
from tkinter import ttk, messagebox
from tkinter import font as tkfont
import platform

# ----------------------------------------
#  DPI awareness (Windows) — жоғары сапалы рендеринг үшін
# ----------------------------------------
# Windows-та жоғары DPI экранында tkinter өшіріліп көрінбеуі мүмкін.
# Сондықтан мүмкін болса процесс үшін DPI awareness қосамыз.
if platform.system() == "Windows":
    try:
        # Қоғамдық Windows 10+ әдістеріне талпыныс
        import ctypes

        # Алдымен жаңа API-ны қолдануға тырысамыз
        try:
            ctypes.windll.shcore.SetProcessDpiAwareness(1)  # PROCESS_SYSTEM_DPI_AWARE = 1
        except Exception:
            # Егер жоғары API жоқ болса, төменгі деңгейдегі әдіске көшеміз
            try:
                ctypes.windll.user32.SetProcessDPIAware()
            except Exception:
                pass
    except Exception:
        pass

# ----------------------------------------
#  Комбинаторика функциялары (факториал және т. б.)
# ----------------------------------------
def faktorial(n):
    return math.factorial(n)

def perestanovka(n):
    return faktorial(n)

def razmeshenie(n, k):
    return faktorial(n) // faktorial(n - k)

def sochetanie(n, k):
    return faktorial(n) // (faktorial(k) * faktorial(n - k))

# ----------------------------------------
#  GUI құру: таза, айқын қаріптермен және ttk стилімен
# ----------------------------------------
root = tk.Tk()
root.title("Комбинаторика калькуляторы")

# Терезе көлемі мен қайта өлшемді болмауын орнату
root.geometry("480x380")
root.resizable(False, False)

# ----------------------------------------
#  Әдепкі қаріпті баптау (жүйелік заманауи қаріп)
#  Бұл жерде 'Segoe UI' Windows-та жақсы, болмаса 'Arial' немесе 'Helvetica' қолданамыз.
# ----------------------------------------
preferred_fonts = ["Segoe UI", "Arial", "Helvetica", "DejaVu Sans"]
chosen_family = None
for f in preferred_fonts:
    try:
        # Намек: егер осындай қаріп жүйеде бар болса таңдаймыз
        test_font = tkfont.Font(root=root, family=f, size=11)
        chosen_family = f
        break
    except Exception:
        continue

if chosen_family is None:
    # Егер ешқайсысы табылмаса, TkDefaultFont-ты қолданамыз
    default_font = tkfont.nametofont("TkDefaultFont")
    default_font.configure(size=11)
else:
    # Әдепкі қаріптерді өзгерту арқылы барлық виджеттерде қолдану
    default_font = tkfont.nametofont("TkDefaultFont")
    default_font.configure(family=chosen_family, size=11)
    text_font = tkfont.Font(family=chosen_family, size=12)
    bold_font = tkfont.Font(family=chosen_family, size=13, weight="bold")

# ----------------------------------------
#  ttk стилін баптау: виджеттер таза және заманауи көрінеді
# ----------------------------------------
style = ttk.Style(root)
# Платформаға байланысты тема таңдау (Windows-та 'vista' немесе 'clam' жақсы)
try:
    if platform.system() == "Windows":
        style.theme_use('vista')
    else:
        style.theme_use('clam')
except Exception:
    pass

style.configure("TLabel", font=default_font)
style.configure("TButton", font=default_font)
style.configure("TEntry", font=default_font)

# ----------------------------------------
#  Виджеттер: интерфейс қарапайым және мәтін айқын
# ----------------------------------------
title_label = ttk.Label(root, text="Комбинаторика формулалары", font=bold_font, anchor="center")
title_label.pack(pady=(16, 8))

# n енгізу
frame_n = ttk.Frame(root)
frame_n.pack(fill="x", padx=20, pady=6)
lbl_n = ttk.Label(frame_n, text="n мәні (барлық элементтер саны):", font=default_font)
lbl_n.pack(side="left")
entry_n = ttk.Entry(frame_n, width=8, font=default_font)
entry_n.pack(side="right")

# k енгізу
frame_k = ttk.Frame(root)
frame_k.pack(fill="x", padx=20, pady=6)
lbl_k = ttk.Label(frame_k, text="k мәні (таңдалатын элементтер саны):", font=default_font)
lbl_k.pack(side="left")
entry_k = ttk.Entry(frame_k, width=8, font=default_font)
entry_k.pack(side="right")

# Нәтиже аймағы (рамка + label)
result_frame = ttk.Frame(root, relief="flat", padding=(10, 10))
result_frame.pack(fill="both", expand=False, padx=20, pady=(10, 0))

result_label = ttk.Label(result_frame, text="", font=text_font, justify="left")
result_label.pack(anchor="w")

# Түсініктеме (аздап күңгірт мәтін)
info_text = (
    "Қайта реттеу – барлық элементтердің реті ескеріледі.\n"
    "Орналастыру – таңдалған элементтердің реті маңызды.\n"
    "Комбинациялар – реттілік маңызды емес, тек элементтер таңдауы есептеледі."
)
info_label = ttk.Label(root, text=info_text, font=default_font, justify="left", foreground="#333333")
info_label.pack(fill="x", padx=20, pady=(8, 4))

# Есептеу функциясы
def esepteu():
    try:
        n = int(entry_n.get().strip())
        k = int(entry_k.get().strip())
    except Exception:
        messagebox.showerror("Қате", "n және k үшін бүтін сандар енгізіңіз.")
        return

    if n < 0 or k < 0 or k > n:
        messagebox.showerror("Қате", "n және k мәндері: 0 ≤ k ≤ n болу керек.")
        return

    p = perestanovka(n)
    a = razmeshenie(n, k)
    c = sochetanie(n, k)

    # Нәтижені форматтап беру (оқылуы жақсы болуы үшін үтірмен бөліп көрсету)
    def with_sep(x):
        return f"{x:,}".replace(",", " ")

    result_text = (
        f"Қайта реттеу : P({n}) = {with_sep(p)}\n"
        f"Орналастыру: A({n}, {k}) = {with_sep(a)}\n"
        f"Комбинациялар:  C({n}, {k}) = {with_sep(c)}"
    )
    result_label.config(text=result_text)

# Батырма бөлігі (жоғары сапалы түйме)
btn_frame = ttk.Frame(root)
btn_frame.pack(pady=12)
calc_button = ttk.Button(btn_frame, text="Есептеу", command=esepteu)
calc_button.pack()

# Пример батырмалары — демо үшін н/к мәндерді бір рет басып қою
def demo_5_3():
    entry_n.delete(0, tk.END); entry_n.insert(0, "5")
    entry_k.delete(0, tk.END); entry_k.insert(0, "3")
    esepteu()

demo_frame = ttk.Frame(root)
demo_frame.pack(pady=(0, 12))
ttk.Button(demo_frame, text="Демо: n=5, k=3", command=demo_5_3).pack()

# Терезені көрсету
root.mainloop()
