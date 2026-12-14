
def ohms_law():
    print("\n=== 欧姆定律计算器 ===")
    print("1. 计算电压 U = I × R")
    print("2. 计算电流 I = U / R")
    print("3. 计算电阻 R = U / I")

    choice = input("请选择功能：")

    try:
        if choice == "1":
            i = float(input("输入电流(A)："))
            r = float(input("输入电阻(Ω)："))
            print("电压 =", i * r, "V")

        elif choice == "2":
            u = float(input("输入电压(V)："))
            r = float(input("输入电阻(Ω)："))
            if r == 0:
                print("电阻不能为零")
            else:
                print("电流 =", u / r, "A")

        elif choice == "3":
            u = float(input("输入电压(V)："))
            i = float(input("输入电流(A)："))
            if i == 0:
                print("电流不能为零")
            else:
                print("电阻 =", u / i, "Ω")

        else:
            print("无效选项")

    except ValueError:
        print("请输入有效数字")


if __name__ == "__main__":
    ohms_law()
