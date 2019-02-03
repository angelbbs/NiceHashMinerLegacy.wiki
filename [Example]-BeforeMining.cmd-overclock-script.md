This is an example to let people know how to implement overclocking for different GPU and mining algo in NHML ForkFix.
Nvidia ONLY.
Based on FF11 code by @angelbbs and his own overclock script.

Update of Feb 3rd, 2019.

```
@echo off
REM *** Place this script in the folder of miner you want to apply overclocking to ***

REM *** Set RUN=TRUE to enable this command script ***
SET RUN=TRUE
REM *** Set NOVISIBLE=TRUE to hide command window  ***
SET NOVISIBLE=TRUE

SetLocal EnableDelayedExpansion
SET LOG=logs/nhml-oc.log
REM Miner name is just for logs, does not influence anything
REM SET MINER=T-Rex
REM Use miner directory name as miner name:
FOR %%a in ("%~dp0\.") DO SET "MINER=%%~nxa"
SET PLATFORM=%1
SET MMODE=%2
SET ALGO=%3
SET DEVLIST=%~4

IF /I "%PLATFORM%"=="AMD" goto amd
IF /I "%PLATFORM%"=="NVIDIA" goto nvidia
goto :end

:nvidia
IF /I "%MMODE%"=="DUAL" goto nvidiadual
echo NVIDIA

FOR %%G IN (%DEVLIST%) DO (
	set GPU=%%G
	echo GPU:  !GPU!
	echo Algo: %ALGO%

REM *** Call OC subroutine with "CoreClock MemoryClock PowerTarget" as parameters ***
REM *** My cards are: GPU0 - ASUS ROG Strix GTX1080Ti                             ***
REM ***               GPU1 - Inno3D iChill HerculeZ X3 GTX1070                    ***
IF /I "%ALGO%"=="x16r" (
	IF "!GPU!"=="0" call :OC 160 -502 70
	IF "!GPU!"=="1" call :OC 130 -502 70

) ELSE IF /I "%ALGO%"=="skunk" (
	IF "!GPU!"=="0" call :OC 160 -502 70
	IF "!GPU!"=="1" call :OC 130 -502 70

) ELSE IF /I "%ALGO%"=="Lyra2Rev3" (
	IF "!GPU!"=="0" call :OC 160 -502 70
	IF "!GPU!"=="1" call :OC 130 -502 70

) ELSE IF /I "%ALGO%"=="CryptoNightHeavy" (
	IF "!GPU!"=="0" call :OC  90 500 70
	IF "!GPU!"=="1" call :OC 100 450 70

) ELSE IF /I "%ALGO%"=="CryptoNightV8" (
	IF "!GPU!"=="0" call :OC  90 500 70
	IF "!GPU!"=="1" call :OC 100 450 70

) ELSE IF /I "%ALGO%"=="ZHash" (
	IF "!GPU!"=="0" call :OC 130 500 70
	IF "!GPU!"=="1" call :OC 110 500 70

) ELSE IF /I "%ALGO%"=="Beam" (
	IF "!GPU!"=="0" call :OC 130 500 70
	IF "!GPU!"=="1" call :OC 110 500 70

) ELSE IF /I "%ALGO%"=="GrinCuckaroo29" (
	IF "!GPU!"=="0" call :OC 130 500 70
	IF "!GPU!"=="1" call :OC 110 500 70

) ELSE IF /I "%ALGO%"=="DaggerHashimoto" (
	IF "!GPU!"=="0" call :OC    0 600 65
	IF "!GPU!"=="1" call :OC -110 450 70

) ELSE (
	echo Undefined Algorithm=%ALGO%, Default OC & SET ALGO=DEFAULT-%ALGO%
	IF "!GPU!"=="0" call :OC 110 450 70
	IF "!GPU!"=="1" call :OC 110 450 70
))
goto :end

:nvidiadual
goto :end

:amd
goto :end

:OC
SET CORECLOCK=%1
SET MEMCLOCK=%2
SET PT=%3
IF "%GPU%"=="0" IF /I "%ALGO%"=="DaggerHashimoto" start /B /MIN D:\Crypto\ethlargement\Pill.exe
REM I use GNU date to get nicely formatted date and time. http://gnuwin32.sourceforge.net/packages/coreutils.htm
C:\Unix\bin\date.exe +"[%%Y-%%m-%%d %%T] [INFO] OverClock GPU%GPU%: core=%CORECLOCK%	memory=%MEMCLOCK%	power=%PT%  (%MINER% %ALGO%)" >> %LOG%
C:\Utils\OverClock\nvidiaInspector.exe -setBaseClockOffset:%GPU%,0,%CORECLOCK% -setMemoryClockOffset:%GPU%,0,%MEMCLOCK% -setPowerTarget:%GPU%,%PT%
GOTO:EOF

:end
echo end
REM Do NOT disable this delay
timeout /t 2 /nobreak
exit
```