1.变量:存数的，代词，指代的就是它所存的那个数
    int a;  int b,c;
	int a=250; int a;a=250;
	int b=a+10; System.out.println(b);
    a = a+10; //在a本身基础之上增10
2.基本数据类型:
  1)int:整型，4个字节，5,25,250...
  2)long:长整型，8个字节，5L,25L,10000000000L...
  3)double:浮点型，8个字节，3.14,25.987,0.5...
  4)boolean:布尔型，1个字节，true,false
  5)char:字符型，2个字节
3.基本数据类型间的转换:
  1)自动类型转:小到大
    强制类型转:大到小
  2)short s1=5,s2-6; 
    short s3=(short)(s1+s2);
4.Scanner接收用户输入:
  1)import java.util.Scanner;
  2)Scanner scan = new Scanner(System.in);
  3)System.out.println("请输入年龄:");
    int age = scan.nextInt();
    double price = scan.nextDouble();


笔记:
1.运算符:
  1)算术:+,-,*,/,%,++,--
  2)关系:>,<,>=,<=,==,!= boolean
  3)逻辑:&&,||,! boolean
  4)赋值:=,+=,-=,*=,/=,%=
  5)字符串连接:+
  6)条件/三目:boolean?数1:数2
2.分支结构:
  1)if结构:1条路
  2)if...else结构:2条路``
  3)if...else if结构:多条路------------明天讲
  4)switch...case结构:多条路-----------明天讲



练习:----------------------每人两次
1)AgeRange年龄判断程序
2)LeapYear闰年判断程序
3)Cashier柜台收银程序
