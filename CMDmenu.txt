@echo off
color 0A
title Irfan Command Center
:menu
cls
echo ====================
echo MENU INTERAKTIF CMD
echo ====================
echo 1. Buka Notepad
echo 2. Buka Calculator
echo 3. Cek IP Address
echo 4. Keluar
echo ====================
set /p pilihan = Masukkan Pilihan (1-4):
if "%pilihan%"=="1" (
start notepad
goto menu
)
if "%pilihan%"=="2" (
start calculator
goto menu
)
if "%pilihan%"=="3" (
ipconfig
pause
goto menu
)
if "%pilihan%=="4" (
echo Terima kasih telah menggunakan Menu!
pause
exit
)
