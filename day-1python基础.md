#!/usr/bin/env python
#-*- coding:utf8 -*-
'''
一.print('hello world')
    第一句python
二.#-*- coding:utf8 -*-（使用utf8编码执行py文件）
   ascill      00000000（用8位表示）
   Unicode     0000000000000000+（最少十六位表示）
   utf8        能用多少表示就用多少表示
   python3 无需关注
三.执行一个操作(例二）
  提醒用户输入 ：用户和密码
  获取用户登录
  正确：登陆成功
  错误：登陆失败
四.变量，n1代指某一个变化的值(例三）
   1.组成；
      字母
      数字
      下划线
   2.变量不能用数字开头
   3.不能使用python关键字
   4.最好不要和python内置的东西重复例如：sum
   5.变量名要有意义例如；
      user_id= '123244445568'
七.条件语句（例四.五）
1：if基本语句
  if 条件：
      内部代码块
  else：
      ......
  print（'...')
2.if支持嵌套
3.if支持多条件
4.如果什么都不想输出可以直接引入关键字pass，不可空着
'''
#例一.
print('hello world')

'''
例二.
永远等待,直到用户输入了值，就会将输入的值赋值给n，n代指用户输入的内容
'''
n1 = input('请输入用户名')
print(n1)
n2 = input('请输入密码')
print(n2)

#例三.变量
n1 = 'alex'
n2 = 'root'
print(n1)
print(n2)

#例四.if语句
#如果一等于一输出欢迎进入第一会所 否则输出欢迎进入一本道
if 1 == 1:
    if 2 == 2:
        print('欢迎进入一本道')
    else:
        print('欢迎进入定金热')
else:
    print('欢迎进jjjhj')

#例五.
inp = input('请输入会员级别')
if inp == '高级会员':
    print('美女')
elif inp == '白金会员':
    print('嘤嘤嘤')
elif inp == '铂金会员':
    pass#如果什么都不想输出可以直接引入关键字pass
else:
     print('yyy')

