from customtkinter import *
# додала імпорти
from socket import *
import threading

set_appearance_mode("dark")
#set_default_color_theme("green")
set_widget_scaling(1.2)

class MainWindow(CTk):
    def __init__(self):
        super().__init__()
        self.geometry('400x300')
        self.minsize(300, 200)
        self.title("RUST")
        self.attributes("-alpha", 1)
        #self.iconbitmap("images(2).ico")

        self.label = None
        self.entry = None
        # додала нік і сокет
        self.nickname = "person"
        self.sock = None

        self.is_show_menu = False
        self.menu_width = 30        
        self.menu_min = 30
        self.menu_max = 200
        self.speed_animate_menu = 5
        self.anim_id = None

        self.menu_frame = CTkFrame(self, width=self.menu_width, corner_radius=0)
        self.menu_frame.pack(side='left', fill='y')
        self.menu_frame.pack_propagate(False)

        self.btn = CTkButton(self.menu_frame, text='▶',fg_color = "red",hover_color="darkred",border_color="red", width=30,corner_radius=20,
                             command=self.toggle_show_menu)
        self.btn.pack(anchor='nw')

        self.main_area = CTkFrame(self, fg_color='red',corner_radius=5)
        self.main_area.pack(side='right', fill='both', expand=True)

        self.bottom_bar = CTkFrame(self.main_area, fg_color='red',corner_radius=20)
        self.bottom_bar.pack(side='bottom', fill='x', padx=5, pady=5)

        # додала command
        self.send_button = CTkButton(self.bottom_bar, text='>', width=50,fg_color="red",hover_color="darkred",border_color="red", height=40,corner_radius=20,
                                     command=self.send_message)
        self.send_button.pack(side='right', padx=(5, 0))

        self.message_entry = CTkEntry(self.bottom_bar,
                                      placeholder_text='Введіть повідомлення:',corner_radius=20,
                                      height=40)
        self.message_entry.pack(side='left', fill='x', expand=True)
        # додала enter
        self.message_entry.bind('', lambda event: self.send_message())

        self.chat_field = CTkScrollableFrame(self.main_area)
        self.chat_field.pack(side='top', fill='both', expand=True, padx=5, pady=(5, 0))

        # додала виклик підключення
        self.connect_to_server()

    def toggle_show_menu(self):
        if self.is_show_menu:
            self.is_show_menu = False
            self.btn.configure(text='▶')
            if self.label:
                self.label.destroy()
                self.label = None
            if self.entry:
                self.entry.destroy()
                self.entry = None
        else:
            self.is_show_menu = True
            self.btn.configure(text='◀')
            self.label = CTkLabel(self.menu_frame, text='Імʼя')
            self.label.pack(pady=(30, 5))
            self.entry = CTkEntry(self.menu_frame)
            self.entry.pack(padx=5)

        if self.anim_id:
            self.after_cancel(self.anim_id)
        self.show_menu()

    def show_menu(self):
        target = self.menu_max if self.is_show_menu else self.menu_min

        if self.menu_width < target:
            self.menu_width = min(self.menu_width + self.speed_animate_menu, target)
        elif self.menu_width > target:
            self.menu_width = max(self.menu_width - self.speed_animate_menu, target)

        self.menu_frame.configure(width=self.menu_width)

        if self.menu_width != target:
            self.anim_id = self.after(10, self.show_menu)
        else:
            self.anim_id = None

    # додала add_message
    def add_message(self, message, img=None,mine=False):
        color="red" if mine else "gray"
        side= "e" if mine else 'w'
        message_frame = CTkFrame(self.chat_field, fg_color=color)
        message_frame.pack(pady=5, anchor=side)
        wraplenght_size = max(self.winfo_width()-self.menu_width-60, 100)
        if img:
            pass
        else:
            CTkLabel(message_frame, text=message, text_color='white',
                     wraplength=wraplenght_size, justify='left').pack(padx=10, pady=5)

    # додала connect_to_server
    def connect_to_server(self):
        try:
            self.sock = socket(AF_INET, SOCK_STREAM)
            self.sock.settimeout(3)
            self.sock.connect(('localhost', 8080))
            self.sock.settimeout(None)
            threading.Thread(target=self.recv_message, daemon=True).start()
        except:
            self.sock = None
            self.add_message('Немає підключення до сервера')

    # додала recv_message
    def recv_message(self):
        buffer = ''
        while True:
            try:
                chunk = self.sock.recv(4096)
                if not chunk:
                    break
                buffer += chunk.decode()
                while "\n" in buffer:
                    line, buffer = buffer.split("\n", 1)
                    self.handle_line(line.strip())
            except:
                break
        if self.sock:
            self.sock.close()
            self.sock = None

    # додала handle_line
    def handle_line(self, line):
        if not line:
            return
        parts = line.split("@", 2)
        if parts[0] == "TEXT" and len(parts) == 3:
            sender, text = parts[1], parts[2]
            if sender == self.nickname:
                return
            self.after(0, lambda: self.add_message(f"{sender}: {text}"))

    # додала send_message
    def send_message(self):
        message = self.message_entry.get()
        if not message:
            return
        if not self.sock:
            self.add_message('Немає підключення до сервера')
            return
        try:
            data = f"TEXT@{self.nickname}@{message}\n"
            self.sock.sendall(data.encode())
            self.add_message(f"{self.nickname}: {message}", mine=True)
            self.message_entry.delete(0, END)
        except:
            self.add_message('Не вдалося надіслати повідомлення')

win = MainWindow()
win.mainloop()
