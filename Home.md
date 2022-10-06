Welcome to the GYM_reservation wiki!

### app.py


import os.path
import toga
from toga.style import Pack
from toga.style.pack import COLUMN, ROW,LEFT,RIGHT,CENTER
from gettext import textdomain
import sys

sys.path.append(os.path.dirname(os.path.abspath(__file__)))
import check
import login
import select_aer_muc_tra
import traffic


class main_win(toga.App):
    def setName(self, name: str):
        self.machine_name = name

    def setId(self, name: str):
        self.user_id = name

    def getId(self):
        return self.user_id

    def getName(self):
        return self.machine_name

    def startup(self):
        self.machine_name = '1'
        self.user_id = ''
        self.check_value = 1
        self.main_box = toga.Box(style=Pack(direction=COLUMN))
        self.main_window = toga.MainWindow(title=self.name + '예약하기')
        self.main_in_box = toga.Box(style=Pack(direction=COLUMN))
        self.main_window.content = self.main_box
        self.pre_box = None

        # 처음 보여주는 화면
        self.login_view_1st = login.login(self.login, self.select_amt_view)
        self.main_box.add(self.login_view_1st.getIntroBox())
        self.main_window.show()

        # 사용할 모든 화면들
        self.traffic_view = traffic.traffic_view().get_traffic(self.goback)
        self.select_amt = select_aer_muc_tra.select_exercise().select_getBox(self.change_view, self.finish)
        self.check_view_4th = check.reservetime(self.goback, self.Reservation, self.getId())
        self.reserve_view_3rd = self.machine_getBox()
        self.muscle_view = self.muscle_getBox()
        self.now_box = self.login_view_1st.getIntroBox()

    def login(self, widget):
        ID = self.login_view_1st.ID_input.value
        PW = self.login_view_1st.PW_input.value

        path = os.path.dirname(os.path.abspath(__file__))
        path = os.path.join(path, "IDPW.txt")
        f = open(path, 'r', encoding='UTF-8')

        while 1:
            line = f.readline()
            line = line.strip()
            user_info = line.split(':')

            if not line:
                self.login_view_1st.login_fail()
                break
            else:
                if str(ID) == user_info[0] and str(PW) == user_info[1]:
                    self.login_view_1st.login_sucs()
                    self.setId(user_info[0])
                    break
                else:
                    continue

        f.close()

    def to_traffic(self, widget):
        self.main_box.remove(self.now_box)
        self.main_box.add(self.traffic_view)
        self.pre_box = self.now_box
        self.now_box = self.traffic_view

    def goback(self, widget):
        self.main_box.remove(self.now_box)
        self.main_box.add(self.pre_box)
        self.now_box = self.pre_box

    def goback_button(self, widget):
        self.main_box.remove(self.now_box)
        self.main_box.add(self.select_amt)
        self.pre_box = self.now_box
        self.now_box = self.select_amt

    def reserve(self):
        self.main_box.remove(self.now_box)
        self.main_box.add(self.reserve_view_3rd)
        self.pre_box = self.now_box
        self.now_box = self.reserve_view_3rd

    def name_check(self, name):
        self.setName(name)
        self.main_box.remove(self.now_box)
        self.main_box.add(self.reserve_view_3rd)
        self.pre_box = self.now_box
        self.now_box = self.reserve_view_3rd

    def select_amt_view(self):
        self.main_box.remove(self.now_box)
        self.main_box.add(self.select_amt)
        self.pre_box = self.now_box
        self.now_box = self.select_amt

    def to_check(self, widget: toga.Button):
        bt = widget.text.strip()
        self.main_box.remove(self.now_box)
        self.setName(bt)
        self.ch_view = self.check_view_4th.check_getBox(self.getName(), self.getId())
        self.main_box.add(self.ch_view)
        self.pre_box = self.now_box
        self.now_box = self.ch_view

    def finish(self, widget):
        self.main_window.close()

    def change_view(self, widget: toga.Button):
        view_text = widget.text.strip()
        self.main_box.remove(self.now_box)
        if view_text == '근력 운동':
            self.main_box.add(self.muscle_view)
            self.pre_box = self.now_box
            self.now_box = self.muscle_view
        elif view_text == '유산소 운동':
            self.aero_view = self.reserve_view_3rd
            self.main_box.add(self.aero_view)
            self.pre_box = self.now_box
            self.now_box = self.aero_view
        elif view_text == '헬스장 트래픽 확인':
            self.main_box.add(self.traffic_view)
            self.pre_box = self.now_box
            self.now_box = self.traffic_view

    # 주요 함수
    def machine_getBox(self):

        path = os.path.dirname(os.path.abspath(__file__))
        path = os.path.join(path, "data_sample.txt")

        main_box = toga.Box(style=Pack(direction=COLUMN))
        run_box1 = toga.Box(style=Pack(direction=ROW, height=100, width=100))
        run_box2 = toga.Box(style=Pack(direction=ROW, height=100, width=100))
        run_box3 = toga.Box(style=Pack(direction=ROW, height=100, width=100))
        cycle_box1 = toga.Box(style=Pack(direction=ROW, height=100, width=100))
        cycle_box2 = toga.Box(style=Pack(direction=ROW, height=100, width=100))
        cycle_box3 = toga.Box(style=Pack(direction=ROW, height=100, width=100))
        self.running_lab = toga.Label('런닝머신', style=Pack(alignment='left'))
        self.cycle_lab = toga.Label('싸이클', style=Pack(alignment='left'))

        walking_box = toga.Box(style=Pack(direction=COLUMN))
        cycle_box = toga.Box(style=Pack(direction=COLUMN, padding=(0, 0, 0, 0)))
        run_butt_obj = list()
        cyc_butt_obj = list()
        f = open(
            path,
            "r",
            encoding="UTF-8",
        )

        run_lst = list()
        cyc_lst = list()
        while 1:
            line = f.readline().strip()
            if not line:
                break
            else:
                if "run" in line:
                    run_lst.append(line)
                elif "cyc" in line:
                    cyc_lst.append(line)
        for x in range(len(run_lst)):
            run_butt_obj.append(
                toga.Button(
                    text=run_lst[x],
                    on_press=self.to_check,
                    style=Pack(padding=(10)),
                )
            )
            if 0 <= x < 4:
                run_box1.add(run_butt_obj[x])
            elif 4 <= x < 8:
                run_box2.add(run_butt_obj[x])
            else:
                run_box3.add(run_butt_obj[x])

        for x in range(len(cyc_lst)):
            cyc_butt_obj.append(
                toga.Button(text=cyc_lst[x], on_press=self.to_check, style=Pack(padding=(10)))
            )

            if 0 <= x < 4:
                cycle_box1.add(cyc_butt_obj[x])
            elif 4 <= x < 8:
                cycle_box2.add(cyc_butt_obj[x])
            else:
                cycle_box3.add(cyc_butt_obj[x])

        cycle_run_button = toga.Button("싸이클 런", on_press=self.to_check, style=Pack(padding=(10)))
        cycle_box3.add(cycle_run_button)

        walking_box.add(self.running_lab)
        walking_box.add(run_box1)
        walking_box.add(run_box2)
        walking_box.add(run_box3)
        cycle_box.add(self.cycle_lab)
        cycle_box.add(cycle_box1)
        cycle_box.add(cycle_box2)
        cycle_box.add(cycle_box3)

        finish_button=toga.Button(text='뒤로가기', on_press=self.goback_button)

        main_box.add(walking_box)
        main_box.add(cycle_box)
        main_box.add(finish_button)

        return main_box

    def muscle_getBox(self):
        path = os.path.dirname(os.path.abspath(__file__))
        mus_main_box = toga.ScrollContainer(style=Pack(direction=ROW))
        path = os.path.join(path, "weigh.txt")
        f = open(path, 'r', encoding="UTF-8")
        main_box = toga.Box(style=Pack(direction=COLUMN))
        box1 = toga.Box(style=Pack(padding=(0, 0, 0, 50), direction=ROW))  # 프리웨이트
        box2_1 = toga.Box(style=Pack(direction=ROW))  # 렛풀다운
        box2_2 = toga.Box(style=Pack(padding_left=250, alignment=RIGHT, direction=ROW))
        box2_3 = toga.Box(style=Pack(padding_left=250, alignment=RIGHT, direction=ROW))

        box3 = toga.Box(style=Pack(padding_left=100, direction=ROW))
        box4 = toga.Box(style=Pack(padding_left=100, direction=ROW))
        box5_1 = toga.Box(style=Pack(padding=(50, 0, 0, 50), direction=ROW))
        box5_2 = toga.Box(style=Pack(direction=ROW))

        mechine_name = list()
        while (1):
            line = f.readline()
            line = line.strip()
            if not line:
                break
            else:
                mechine_name.append(line)
        mechine_button_obj = list()

        for x in range(0, len(mechine_name)):
            if mechine_name[x] != '1':
                print(mechine_name[x])
                mechine_button_obj.append(toga.Button(text=mechine_name[x], on_press=self.to_check, style=Pack(padding=(10))))
            else:
                mechine_button_obj.append('1')
        a = 0

        while (1):
            if mechine_name[a] != '1':
                box1.add(mechine_button_obj[a])

                a += 1
            else:

                a += 1
                break

        while (1):
            if mechine_name[a] != '1':

                box2_1.add(mechine_button_obj[a])

                a += 1
            else:

                a += 1
                break

        while (1):
            if mechine_name[a] != '1':
                box2_2.add(mechine_button_obj[a])
                a += 1
            else:

                a += 1
                break

        while (1):
            if mechine_name[a] != '1':
                box2_3.add(mechine_button_obj[a])
                a += 1
            else:
                a += 1
                break

        while (1):
            if mechine_name[a] != '1':
                box3.add(mechine_button_obj[a])
                a += 1
            else:
                a += 1
                break
        while (1):
            if mechine_name[a] != '1':
                box4.add(mechine_button_obj[a])
                a += 1
            else:
                a += 1
                break
        for x in range(a, len(mechine_button_obj) - 5):
            box5_1.add(mechine_button_obj[x])
        a += 4
        for x in range(a, len(mechine_button_obj)):
            box5_2.add(mechine_button_obj[x])

        main_box.add(box1)
        main_box.add(box2_1)
        main_box.add(box2_2)
        main_box.add(box2_3)
        main_box.add(box3)
        main_box.add(box4)
        main_box.add(box5_1)
        main_box.add(box5_2)
        finish_button = toga.Button(text='뒤로가기', on_press=self.goback_button)
        main_box.add(finish_button)
        mus_main_box.content = main_box
        return mus_main_box

    def Reservation(self, widget):
        if self.check_view_4th.gettime() != '시간을 선택해주세요':
            name = '예약이 완료되었습니다.'
            path = os.path.dirname(os.path.abspath(__file__))
            path = os.path.join(path, "예약현황.txt")
            f = open(path, 'a', encoding='UTF-8')
            f.write('\n' + self.user_id + ';' + self.machine_name + ';' + self.check_view_4th.gettime())
            f.close()
            self.main_box.remove(self.now_box)
            self.main_box.add(self.pre_box)
            sus_label = toga.Label('예약이 완료되었습니다.\n'+'기구이름 : '+self.machine_name+'시간 : '+self.check_view_4th.gettime(),
                                      style=Pack(text_align='center', font_size=27, font_weight='bold',
                                                 color="#003777"))
            self.now_box = self.pre_box
            self.reserve_view_3rd.add(sus_label)
        else:
            cancel_box = toga.Box(style=Pack(direction=ROW))
            title_label1 = toga.Label('시간을 올바르게 선택해주세요.',
                                      style=Pack(text_align='center', font_size=27, font_weight='bold',
                                                 color="#003777"))
            if self.check_value == 1:
                cancel_box.add(title_label1)
                self.check_value = 2
            else:
                pass
            self.ch_view.add(cancel_box)

def main():
    return main_win()

이 코드는 각각의 화면으로 옮기는 함수를 저장하고 값을 받아와야하는 화면을 함수화하여 저장하였습니다.

### login.py
import toga
from toga.style import Pack
from toga.style.pack import COLUMN, ROW

class login:
    def __init__(self, button_func, reserve_func):

        # Title
        header_box = toga.Box()
        header_view = toga.ImageView(id="view", image="header.png", style=Pack(height=60, width=430))
        header_box.add(header_view)
        header_box.style.update(direction=COLUMN, alignment="center")

        image_box = toga.Box()
        logo_view = toga.ImageView(id="view", image="logo.png", style=Pack(height=150, width=150))
        image_box.add(logo_view)
        image_box.style.update(direction=COLUMN, alignment="center", padding_top=30)

        title_label1 = toga.Label('연세대학교 미래캠퍼스',
                                  style=Pack(text_align='center', font_size=27, font_weight='bold', color="#003777"))
        title_label2 = toga.Label('헬스장 예약 시스템',
                                  style=Pack(text_align='center', font_size=27, font_weight='bold', color="#003777"))
        self.nex_page = reserve_func
        title_box = toga.Box()
        title_box.add(header_box)
        title_box.add(image_box)
        title_box.add(title_label1)
        title_box.add(title_label2)
        title_box.style.update(direction=COLUMN, alignment="center", flex=2)

        # Login
        self.fail = toga.Label("", style=Pack(text_align='center', font_size=20, color="RED"))
        fail_box = toga.Box()
        fail_box.add(self.fail)

        self.ID_input = toga.TextInput(style=(Pack(height=25, width=300)))
        ID_box = toga.Box()
        ID_box.add(self.ID_input)
        ID_box.style.update(direction=ROW, height=10, width=300, padding=5, flex=1)

        self.PW_input = toga.PasswordInput(style=(Pack(height=25, width=300)))
        PW_box = toga.Box()
        PW_box.add(self.PW_input)
        PW_box.style.update(direction=ROW, height=10, width=300, padding=5)

        button = toga.Button("LOGIN", on_press=button_func)
        button.style.update()
        button_box = toga.Box()
        button_box.add(button)
        button_box.style.update(direction=COLUMN, height=25, width=300, padding=5)

        login_box = toga.Box()
        login_box.add(fail_box)
        login_box.add(ID_box)
        login_box.add(PW_box)
        login_box.add(button_box)
        login_box.style.update(direction=COLUMN, alignment='center', flex=5)

        # NULL_Box
        NULL_box = toga.Box()
        NULL_box.style.update(flex=2)

        # Main_Box
        self.intro_box = toga.Box(style=Pack(direction=COLUMN, alignment='center', background_color="white"))
        self.intro_box.add(title_box)
        self.intro_box.add(login_box)

    def getIntroBox(self):
        return self.intro_box

    def login_fail(self):
        self.fail.text = "로그인 실패, 정보를 다시 확인하세요."

    def login_sucs(self):
        self.fail.text = "로그인 성공"
        self.nex_page()



이 코드는 처음 화면을 시작했을 때, 로그인을 보여주는 코드입니다.


### check.py
import os.path
import toga
from toga.style import Pack
from toga.style.pack import COLUMN, ROW

tmpname = 'res'
stime = '9:00'




class reservetime:
    def __init__(self, pre_view, res_fun, u_id):
        self.pre_view = pre_view
        self.resfunc = res_fun
        self.UID = u_id
    def setuid(self, value):
        self.UID = value

    def getuid(self):
        return self.UID

    def setstime(self, value):
        global stime
        stime = value

    def gettime(self):
        global stime
        return stime

    def getName(self):
        return self.name

    def selection_handler(self, widget):
        self.setstime(self.time_select.value)

    def setName(self, name: str):
        self.name = name

    def check_getBox(self, name: str, id:str):
        self.name = name
        #name = 머신이름
        print(self.setuid(id))
        path = os.path.dirname(os.path.abspath(__file__))
        path = os.path.join(path, "예약현황.txt")
        time = ['시간을 선택해주세요', "09:00", "09:30", "10:00", "10:30", "11:00", "11:30", "12:00", "12:30", "13:00", "13:30", "14:00",
                "14:30", "15:00", "15:30", "16:00", "16:30", "17:00", "17:30", "18:00", "18:30", "19:30", "20:00",
                "20:30", "21:00", "21:30"]
        f = open(path, 'r', encoding='UTF-8')
        res = list()
        while True:
            line = f.readline()
            if not line:
                break
            else:
                userinfo = line.split(';')
                if userinfo[1] == self.name:
                    res.append(userinfo[2].strip())
                    print(self.getuid())
                if userinfo[0] == self.getuid():
                    if userinfo[1] != self.name:
                        res.append(userinfo[2].strip())

        for x in range(len(res)):
            time.remove(res[x])
        f.close()

        self.time_select = toga.Selection(items=time,
                                          on_select=self.selection_handler)
        time_label = toga.Label("예약할 시간을 선택하세요.", style=Pack(text_align='center',
                                                             padding_top=30, padding_bottom=10, font_size=10))

        check_box = toga.Box(style=Pack(direction=COLUMN, alignment='center'))
        check_box.add(time_label)
        check_box.add(self.time_select)

        # 예 아니오 버튼 설정
        button1 = toga.Button("예", on_press=self.resfunc,
                              style=Pack(height=40, width=100, padding=5, background_color='#ffffff'))
        button2 = toga.Button("아니요", on_press=self.pre_view,
                              style=Pack(height=40, width=100, padding=5, background_color='#ffffff'))
        button3 = toga.Button("뒤로가기", on_press=self.pre_view,
                              style=Pack(height=40, width=100, padding=5, background_color='#ffffff'))

        button_box = toga.Box(style=Pack(direction=ROW))
        button_box.add(button1)
        button_box.add(button2)
        button_box2 = toga.Box(style=Pack(direction=COLUMN))
        button_box2.add(button3)
        reserve_box = toga.Box(style=Pack(direction=COLUMN, alignment='center'))
        reserve_box.add(check_box)
        reserve_box.add(button_box)
        reserve_box.add(button_box2)
        return reserve_box

이 코드는 예약할 버튼을 눌렀을 때, 그것에 대한 시간을 알려주고 고를 수 있게 하는 코드입니다.

### traffic.p

"""
My first application
"""
from ctypes import alignment
from gettext import textdomain
import os.path
from tkinter import CENTER, font
import toga
from toga.style import Pack
from toga.style.pack import COLUMN, ROW
from pathlib import Path

run_butt_obj = list()
cyc_butt_obj = list()


# 중앙값: padding(0,0,0,285)
class traffic_view:
    def get_traffic(self, pre_view):
        self.pre_view = pre_view
        ret_box=toga.Box(style=Pack(direction=COLUMN, alignment=CENTER))
        sec_main = toga.Box(style=Pack(direction=ROW, alignment=CENTER))
        main_box = toga.ScrollContainer(style=Pack(alignment=CENTER))
        path = os.path.dirname(os.path.abspath(__file__))
        path = os.path.join(path, "예약현황.txt")
        f = open(path, 'r', encoding="UTF-8")

        time = ["09:00", "09:30", "10:00", "10:30", "11:00", "11:30", "12:00", "12:30", "13:00", "13:30", "14:00",
                "14:30", "15:00", "15:30", "16:00", "16:30", "17:00", "17:30", "18:00", "18:30", "19:30", "20:00",
                "20:30", "21:00", "21:30"]

        f = open(path, 'r', encoding="UTF-8")
        sum = [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
        count = 0
        while (1):
            line = f.readline()
            line = line.strip()
            if not line:
                break
            else:
                line = line.split(';')

            for x in range(len(time)):

                if line[2] == time[x]:
                    sum[x] += 1

        time_lis = list()
        traffic_list = list()
        time_box = toga.Box(style=Pack(height=100, width=100, direction=COLUMN))
        col_box = toga.Box(style=Pack(height=100, width=100, direction=COLUMN))
        for x in range(len(time)):
            time_lis.append(
                toga.Label(text=time[x], style=Pack(font_size=20, alignment=CENTER, height=25, font_weight='bold')))
            time_box.add(time_lis[x])

        for x in range(len(sum)):
            col = ''
            if sum[x] >= 0 and sum[x] < 10:
                col = 'green'
            elif sum[x] >= 10 and sum[x] < 25:
                col = 'yellow'
            else:
                col = 'red'
            traffic_list.append(toga.Box(style=Pack(height=25, width=200, background_color=col)))
            col_box.add(traffic_list[x])
        sec_main.add(time_box)
        sec_main.add(col_box)
        ret_box.add(sec_main)
        button3 = toga.Button("뒤로가기", on_press=self.pre_view,
                              style=Pack(height=40, width=100, padding=5, background_color='#ffffff'))
        ret_box.add(button3)
        main_box.content = ret_box
        f.close()
        return main_box

    def show_second_window(self, widget):
        w = widget
        i = 0
        for x in run_butt_obj:
            if x == w:
                break
            i += 1
#이 코드는 헬스장 이용에 대한 트래픽을 보여주는 코드입니다.

### select_aer_muc_tra.py

import toga
from toga.style import Pack
from toga.style.pack import COLUMN, ROW, CENTER

class select_exercise:
    def select_getBox(self, change_view, finish):
        self.changeview = change_view
        self.finish = finish
        # ScrollContainer 은 add 대신 content 사용
        main_box = toga.ScrollContainer(style=Pack(direction=COLUMN))
        pag_label = toga.Label(
            "수행하실 운동 유형을 선택해 주세요.",
            style=Pack(text_align=CENTER, padding=(50, 5, 50, 5)),
        )
        button_box = toga.Box(style=Pack(direction=COLUMN, alignment=CENTER))
        aerobic_button = toga.Button(
            "유산소 운동", on_press=self.changeview, style=Pack(padding=(20))
        )
        weight_button = toga.Button(
            "근력 운동", on_press=self.changeview, style=Pack(padding=(20))
        )
        traffic_button = toga.Button("헬스장 트래픽 확인", on_press=self.changeview, style=Pack(padding=20))
        finish_button = toga.Button("종료", on_press=self.finish, style=Pack(padding=20))
        usa_view = toga.ImageView(
            id="view",
            image="usa.jpg",
            style=Pack(width=150, height=150),
        )
        mus_view = toga.ImageView(
            id="view",
            image="arnold.jpeg",
            style=Pack(width=150, height=150),
        )
        aero_box = toga.Box(style=Pack(direction=ROW, alignment=CENTER))
        weigh_box = toga.Box(style=Pack(direction=ROW, alignment=CENTER))
        aero_box.add(aerobic_button)
        aero_box.add(usa_view)
        weigh_box.add(weight_button)
        weigh_box.add(mus_view)

        button_box.add(pag_label)
        button_box.add(aero_box)
        button_box.add(weigh_box)

        button_box.add(traffic_button)
        button_box.add(finish_button)
        main_box.content = button_box
        return main_box
이 코드는 로그인을 한 후, 운동 종류에 대해서 선택하는 화면을 보여주는 코드입니다.

