# codalpha_translator_AI

from tkinter import *
from tkinter import ttk, messagebox
from googletrans import Translator, LANGUAGES
import pyperclip

# Translator object
translator = Translator()

# Function for translation
def translate_text():
    try:
        source = source_lang.get()
        target = target_lang.get()

        input_text = input_box.get("1.0", END).strip()

        if input_text == "":
            messagebox.showwarning("Warning", "Enter text")
            return

        translated = translator.translate(
            input_text,
            src=source,
            dest=target
        )

        output_box.delete("1.0", END)
        output_box.insert(END, translated.text)

    except Exception as e:
        messagebox.showerror("Error", str(e))


# Function for copy button
def copy_text():
    translated_text = output_box.get("1.0", END)
    pyperclip.copy(translated_text)
    messagebox.showinfo("Copied", "Text copied successfully")


# Main window
root = Tk()
root.title("Language Translation Tool")
root.geometry("700x500")

Label(root, text="Language Translation Tool",
      font=("Arial",16,"bold")).pack(pady=10)

# Input text
Label(root, text="Enter Text").pack()

input_box = Text(root, height=5, width=60)
input_box.pack()

# Languages list
language_codes = list(LANGUAGES.keys())

frame = Frame(root)
frame.pack(pady=10)

Label(frame, text="Source").grid(row=0, column=0)

source_lang = ttk.Combobox(
    frame,
    values=language_codes,
    width=15
)
source_lang.set("en")
source_lang.grid(row=0,column=1,padx=10)

Label(frame,text="Target").grid(row=0,column=2)

target_lang = ttk.Combobox(
    frame,
    values=language_codes,
    width=15
)

target_lang.set("hi")
target_lang.grid(row=0,column=3,padx=10)

Button(root,
       text="Translate",
       command=translate_text,
       bg="lightblue").pack(pady=10)

Label(root,text="Translated Text").pack()

output_box = Text(root,height=5,width=60)
output_box.pack()

Button(root,
       text="Copy Text",
       command=copy_text,
       bg="lightgreen").pack(pady=10)

root.mainloop()
