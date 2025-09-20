HLBot AHK v2 — kompletny szkielet z auto OCR, ustawieniami, Home, patrolem i nagrywaniem trasy
Masz gotowy, szczegółowy projekt AutoHotkey v2 z:

auto OCR (włącz/wyłącz) i ręcznymi ustawieniami (język, PSM, obszar, wzorce),

zakładką Home: autodetekcja okna gry, Połącz i zapis ostatniego wyboru,

modułami: AutoMetiny (kolor + OCR + patrol), AutoBossy (kolor + OCR), AutoExp (rotacja),

pamięcią celów targets.ini (wskazanie koloru/obiektu z poziomu UI),

nagrywaniem/ładowaniem/zapisywaniem trasy patrolu do CSV,

uruchamianiem z uprawnieniami administratora,

logowaniem do pliku i okna, konfiguracją INI.

Wymagane: AutoHotkey v2, GDI+ for AHK (Gdip.ahk), Tesseract OCR w PATH.

Struktura projektu
Kod
HLBot/
├─ src/
│  ├─ BotRunner.ahk
│  ├─ Utils.ahk
│  ├─ UI/
│  │  └─ Styles.ahk
│  ├─ Core/
│  │  ├─ AppState.ahk
│  │  ├─ Logger.ahk
│  │  └─ Config.ahk
│  └─ Modules/
│     ├─ AutoMetiny.ahk
│     ├─ AutoBossy.ahk
│     └─ AutoExp.ahk
├─ config/
│  ├─ config.ini
│  ├─ keybinds.ini
│  ├─ targets.ini
│  └─ patrol_metin.csv
├─ assets/
│  ├─ icons/app.ico
│  └─ sounds/
│     ├─ toggle_on.wav
│     └─ toggle_off.wav
└─ dist/
src/BotRunner.ahk
ahk
#Requires AutoHotkey v2.0
#SingleInstance Force
#Warn

; Uruchom z uprawnieniami administratora
if !A_IsAdmin {
    try {
        Run '*RunAs "' A_AhkPath '" /restart "' A_ScriptFullPath '"'
        ExitApp()
    } catch e {
        MsgBox "Nie udało się uzyskać uprawnień administratora. Część funkcji może nie działać."
    }
}

SetWorkingDir A_ScriptDir "\.."

#include src/Core/AppState.ahk
#include src/Core/Logger.ahk
#include src/Core/Config.ahk
#include src/UI/Styles.ahk
#include src/Utils.ahk
#include src/Modules/AutoMetiny.ahk
#include src/Modules/AutoBossy.ahk
#include src/Modules/AutoExp.ahk

; Inicjalizacja
App := AppState.New()
Logger.Init("bot.log")
App.Config := Config.Load("config/config.ini")
App.Keys := Config.Load("config/keybinds.ini")

; OCR config
App.OCR := {
    Auto: App.Config.Get("OCR","Auto","1")="1",
    Lang: App.Config.Get("OCR","Lang","eng"),
    PSM: Integer(App.Config.Get("OCR","PSM","7")),
    Area: App.Config.Get("OCR","Area","800,50,1100,80"),
    PatternBoss: App.Config.Get("OCR","PatternBoss","(BOSS)"),
    PatternMetin: App.Config.Get("OCR","PatternMetin","Metin")
}

; Targets ini
if !FileExist("config\targets.ini")
    FileAppend("", "config\targets.ini", "UTF-8")

; Patrol (AutoMetiny)
App.Patrol := Utils.PatrolLoad("config\patrol_metin.csv") ; lista punktów [{x:...,y:...}]
App.PatrolRecording := false

; GUI
gui := Gui("+AlwaysOnTop +MinSize520x520", "HLBot Panel")
Styles.Apply(gui)
gui.MarginX := 10, gui.MarginY := 10

tab := gui.Add("Tab3", "w500 h460", ["Home","Panel","Ustawienia AutoMetiny","Ustawienia AutoBossy","OCR"])

; ========== HOME ==========
tab.UseTab(1)
gui.Add("Text",, "Wykryte procesy gry:")
lbProcs := gui.Add("ListBox", "w480 h150")
btnRefresh := gui.Add("Button", "w120", "Odśwież")
btnConnect := gui.Add("Button", "x+10 w120", "Połącz")
txtConn := gui.Add("Text", "xm y+10 w480 cBlue", "Nie połączono")

btnRefresh.OnEvent("Click", (*) => RefreshGames())
btnConnect.OnEvent("Click", (*) => ConnectSelected())

RefreshGames() {
    items := Utils.ListGameProcesses(["metin2client.bin","metin2client.exe"])
    lbProcs.Delete()
    for item in items
        lbProcs.Add(item.Title "  [" item.Exe "]")
    last := App.Config.Get("Game","WindowTitle","")
    if last {
        Loop lbProcs.GetCount() {
            if InStr(lbProcs.GetText(A_Index), last) {
                lbProcs.Choose(A_Index)
                break
            }
        }
    } else if items.Length
        lbProcs.Choose(1)
}

ConnectSelected() {
    idx := lbProcs.Value
    if (idx=0) { MsgBox "Wybierz pozycję."; return }
    itemText := lbProcs.Text
    title := Trim(RegExReplace(itemText, "\s+

\[.+\]

$"))
    App.TargetTitle := title
    App.Config.Set("Game","WindowTitle", title)
    Logger.Log("[Home] Połączono z: " title)
    txtConn.Text := "Połączono z: " title
    Utils.FocusGame(title)
}
SetTimer( (*) => RefreshGames(), -10)

; ========== PANEL ==========
tab.UseTab(2)
gui.Add("Text",, "Tick (ms):")
tbTick := gui.Add("Edit", "w80", App.Config.Get("Bot","TickMs","100"))

cbMet := gui.Add("CheckBox",, "AutoMetiny")
cbBos := gui.Add("CheckBox",, "AutoBossy")
cbExp := gui.Add("CheckBox",, "AutoExp")

btnStart := gui.Add("Button", "w120", "Start (F9)")
btnStop  := gui.Add("Button", "x+10 w120", "Stop (F10)")

gui.Add("Text", "xm y+12", "Log:")
edLog := gui.Add("Edit", "w480 h180 ReadOnly -Wrap")
lblStatus := gui.Add("Text", "xm y+8 w480 cBlue", "Idle")

cbMet.OnEvent("Click", (*) => Toggle("AutoMetiny", cbMet.Value))
cbBos.OnEvent("Click", (*) => Toggle("AutoBossy",  cbBos.Value))
cbExp.OnEvent("Click", (*) => Toggle("AutoExp",    cbExp.Value))
btnStart.OnEvent("Click", (*) => StartBot())
btnStop.OnEvent("Click",  (*) => StopBot())

Hotkey("F9",  (*) => StartBot())
Hotkey("F10", (*) => StopBot())
Hotkey("Esc", (*) => ExitApp())

; ========== USTAWIENIA AUTOMETINY ==========
tab.UseTab(3)
gui.Add("Text", "Bold", "Tryb wyszukiwania (Metiny):")
rbMetColor := gui.Add("Radio",, "Po kolorze")
rbMetOCR   := gui.Add("Radio",, "Po OCR")
rbMetBoth  := gui.Add("Radio",, "Kolor + OCR")
modeMet := App.Config.Get("Metin","Mode","both")
rbMetColor.Value := (modeMet="color")
rbMetOCR.Value   := (modeMet="ocr")
rbMetBoth.Value  := (modeMet="both")

row1 := gui.Add("Text",, "Konfiguracja celów:")
btnMetPickColor  := gui.Add("Button",, "Wskaż kolor metina")
btnMetPickTarget := gui.Add("Button", "x+10", "Wskaż metina (OCR+kolor)")
btnMetPickColor.OnEvent("Click", (*) => Utils.PickColorToTargets("Metin"))
btnMetPickTarget.OnEvent("Click", (*) => Utils.PickTargetToTargets("Metin", App))
rbMetColor.OnEvent("Click", (*) => App.Config.Set("Metin","Mode","color"))
rbMetOCR.OnEvent("Click", (*) => App.Config.Set("Metin","Mode","ocr"))
rbMetBoth.OnEvent("Click", (*) => App.Config.Set("Metin","Mode","both"))

gui.Add("Text", "y+10 Bold", "Patrol metinów:")
btnPatStart := gui.Add("Button",, "Start nagrywania")
btnPatStop  := gui.Add("Button", "x+10", "Stop nagrywania")
btnPatAdd   := gui.Add("Button", "x+10", "Dodaj punkt (F3)")
btnPatSave  := gui.Add("Button", "y+10", "Zapisz patrol do CSV")
btnPatLoad  := gui.Add("Button", "x+10", "Wczytaj patrol z CSV")
lvPatrol    := gui.Add("ListView", "xm y+10 w480 h120", ["#", "X", "Y"])

btnPatStart.OnEvent("Click", (*) => PatrolStart())
btnPatStop.OnEvent("Click", (*) => PatrolStop())
btnPatAdd.OnEvent("Click", (*) => PatrolAdd())
btnPatSave.OnEvent("Click", (*) => PatrolSave())
btnPatLoad.OnEvent("Click", (*) => PatrolLoad())

Hotkey("F3", (*) => (App.PatrolRecording ? PatrolAdd() : ""))

PatrolStart() {
    App.PatrolRecording := true
    App.Patrol := [] ; rozpocznij od zera
    lvPatrol.Delete()
    Logger.Log("[Patrol] Nagrywanie START")
}
PatrolStop() {
    App.PatrolRecording := false
    Logger.Log("[Patrol] Nagrywanie STOP")
}
PatrolAdd() {
    MouseGetPos &mx, &my
    App.Patrol.Push({x:mx, y:my})
    lvPatrol.Add(App.Patrol.Length, mx, my)
    Logger.Log("[Patrol] Dodano punkt: " mx "," my)
}
PatrolSave() {
    Utils.PatrolSave("config\patrol_metin.csv", App.Patrol)
    Logger.Log("[Patrol] Zapisano do config\patrol_metin.csv")
}
PatrolLoad() {
    App.Patrol := Utils.PatrolLoad("config\patrol_metin.csv")
    lvPatrol.Delete()
    idx := 1
    for p in App.Patrol
        lvPatrol.Add(idx++, p.x, p.y)
    Logger.Log("[Patrol] Wczytano " App.Patrol.Length " punktów")
}

; ========== USTAWIENIA AUTOBOSSY ==========
tab.UseTab(4)
gui.Add("Text", "Bold", "Tryb wyszukiwania (Bossy):")
rbBosColor := gui.Add("Radio",, "Po kolorze")
rbBosOCR   := gui.Add("Radio",, "Po OCR")
rbBosBoth  := gui.Add("Radio",, "Kolor + OCR")
modeBos := App.Config.Get("Boss","Mode","ocr")
rbBosColor.Value := (modeBos="color")
rbBosOCR.Value   := (modeBos="ocr")
rbBosBoth.Value  := (modeBos="both")

btnBosPickColor  := gui.Add("Button",, "Wskaż kolor bossa")
btnBosPickTarget := gui.Add("Button", "x+10", "Wskaż bossa (OCR+kolor)")
btnBosPickColor.OnEvent("Click", (*) => Utils.PickColorToTargets("Boss"))
btnBosPickTarget.OnEvent("Click", (*) => Utils.PickTargetToTargets("Boss", App))
rbBosColor.OnEvent("Click", (*) => App.Config.Set("Boss","Mode","color"))
rbBosOCR.OnEvent("Click", (*) => App.Config.Set("Boss","Mode","ocr"))
rbBosBoth.OnEvent("Click", (*) => App.Config.Set("Boss","Mode","both"))

; ========== OCR ==========
tab.UseTab(5)
cbAutoOCR := gui.Add("CheckBox",, "Auto OCR (włącz/wyłącz)")
cbAutoOCR.Value := App.OCR.Auto
gui.Add("Text", "xm y+8", "Samodzielne ustawienia OCR:")
gui.Add("Text",, "Język (np. eng, pol):")
tbLang := gui.Add("Edit", "w100", App.OCR.Lang)
gui.Add("Text",, "PSM (np. 7, 6):")
tbPSM := gui.Add("Edit", "w60", App.OCR.PSM)
gui.Add("Text",, "Obszar nazwy (x1,y1,x2,y2):")
tbArea := gui.Add("Edit", "w260", App.OCR.Area)
gui.Add("Text",, "Wzorzec OCR (Boss):")
tbPatBoss := gui.Add("Edit", "w260", App.OCR.PatternBoss)
gui.Add("Text",, "Wzorzec OCR (Metin):")
tbPatMetin := gui.Add("Edit", "w260", App.OCR.PatternMetin)
btnSaveOCR := gui.Add("Button", "w160", "Zapisz OCR")

cbAutoOCR.OnEvent("Click", (*) => ToggleAutoOCR())
btnSaveOCR.OnEvent("Click", (*) => SaveOCRSettings())

ToggleAutoOCR() {
    App.OCR.Auto := !!cbAutoOCR.Value
    App.Config.Set("OCR","Auto", App.OCR.Auto ? "1" : "0")
    Logger.Log("[OCR] Auto OCR => " (App.OCR.Auto ? "ON" : "OFF"))
}
SaveOCRSettings() {
    App.OCR.Lang := tbLang.Value
    App.OCR.PSM := Integer(tbPSM.Value)
    App.OCR.Area := tbArea.Value
    App.OCR.PatternBoss := tbPatBoss.Value
    App.OCR.PatternMetin := tbPatMetin.Value
    App.Config.Set("OCR","Lang", App.OCR.Lang)
    App.Config.Set("OCR","PSM", App.OCR.PSM)
    App.Config.Set("OCR","Area", App.OCR.Area)
    App.Config.Set("OCR","PatternBoss", App.OCR.PatternBoss)
    App.Config.Set("OCR","PatternMetin", App.OCR.PatternMetin)
    Logger.Log("[OCR] Zapisano ustawienia")
}

tab.UseTab()

; Tick
App.TickMs := Integer(App.Config.Get("Bot","TickMs","100"))
tbTick.OnEvent("Change", (*) => (App.TickMs := Max(10, Integer(tbTick.Value)), App.Config.Set("Bot","TickMs", App.TickMs)))

; Pętla i logi
SetTimer(MainLoop, App.TickMs)
gui.Show()

Toggle(name, val) {
    App.Toggles[name] := !!val
    Logger.Log("[Toggle] " . name . " => " . (val ? "ON" : "OFF"))
    SoundPlay "assets\sounds\" . (val ? "toggle_on.wav" : "toggle_off.wav"), "wait"
}

StartBot() {
    if App.Running
        return
    if !App.TargetTitle
        App.TargetTitle := App.Config.Get("Game","WindowTitle","")
    App.Running := true
    lblStatus.Text := "Running..."
    lblStatus.SetFont("cGreen Bold")
    Logger.Log("[Bot] START")

    if App.Toggles["AutoMetiny"] AutoMetiny.Init(App)
    if App.Toggles["AutoBossy"]  AutoBossy.Init(App)
    if App.Toggles["AutoExp"]    AutoExp.Init(App)
}

StopBot() {
    if !App.Running
        return
    App.Running := false
    lblStatus.Text := "Stopped"
    lblStatus.SetFont("cRed Bold")
    Logger.Log("[Bot] STOP")
}

MainLoop() {
    SetTimer(MainLoop, App.TickMs)
    while line := Logger.Pop()
        AppendLog(line)

    if !App.Running
        return

    if !Utils.FocusGame(App.TargetTitle) {
        Logger.Log("[Warn] Brak okna gry: " . (App.TargetTitle?App.TargetTitle:"(nie ustawiono)"))
        return
    }

    if App.Toggles["AutoMetiny"] AutoMetiny.Update(App)
    if App.Toggles["AutoBossy"]  AutoBossy.Update(App)
    if App.Toggles["AutoExp"]    AutoExp.Update(App)
}

AppendLog(text) {
    cur := edLog.Value
    new := (cur ? cur . "`n" : "") . text
    lines := StrSplit(new, "`n")
    if lines.Length > 300
        new := StrJoin(lines.Slice(lines.Length-300+1), "`n")
    edLog.Value := new
}

OnExit(ExitHandler)
ExitHandler(Reason, Code) {
    Logger.Log("[Bot] Exit: " . Reason . " (" . Code . ")")
}
src/Core/AppState.ahk
ahk
class AppState {
    __New() {
        this.Running := false
        this.TargetTitle := ""
        this.TickMs := 100
        this.Toggles := Map()
        this.Config := ""
        this.Keys := ""
        this.OCR := ""
        this.Patrol := []          ; lista punktów {x,y}
        this.PatrolRecording := false
    }
}
src/Core/Logger.ahk
ahk
class Logger {
    static _q := []
    static _path := A_ScriptDir "\bot.log"
    static Init(path := "") {
        if path
            Logger._path := A_ScriptDir "\" path
        FileDelete(Logger._path)
    }
    static Log(msg) {
        t := FormatTime(, "yyyy-MM-dd HH:mm:ss")
        line := "[" . t . "] " . msg
        Logger._q.Push(line)
        FileAppend(line . "`n", Logger._path, "UTF-8")
    }
    static Pop() {
        if Logger._q.Length=0
            return ""
        return Logger._q.RemoveAt(1)
    }
}
src/Core/Config.ahk
ahk
class Config {
    __New(path) => this.path := path
    Get(section, key, def := "") => IniRead(this.path, section, key, def)
    GetInt(section, key, def := 0) => Integer(this.Get(section, key, def))
    Set(section, key, val) => IniWrite(val, this.path, section, key)
    static Load(path) {
        dir := RegExReplace(path, "\

\[^\\]

+$")
        if !DirExist(dir)
            DirCreate dir
        if !FileExist(path) {
            def :=
            (
                "[Game]`nWindowTitle=`n`n" .
                "[Bot]`nTickMs=100`n`n" .
                "[OCR]`nAuto=1`nLang=eng`nPSM=7`nArea=800,50,1100,80`nPatternBoss=(BOSS)`nPatternMetin=Metin`n" .
                "[Metin]`nMode=both`n" .
                "[Boss]`nMode=ocr`n"
            )
            FileAppend(def, path, "UTF-8")
        }
        return Config(path)
    }
}
src/UI/Styles.ahk
ahk
class Styles {
    static Apply(gui) {
        gui.SetFont("s9", "Segoe UI")
    }
}
src/Utils.ahk
ahk
; Uwaga: dodaj #Include Gdip.ahk jeśli używasz lokalnej kopii biblioteki GDI+
class Utils {
    static TargetsIniPath := A_ScriptDir "\config\targets.ini"

    ; Okna/procesy
    static ListGameProcesses(knownExeNames := []) {
        results := []
        for hwnd in WinGetList() {
            title := WinGetTitle(hwnd)
            if !title
                continue
            exe := ""
            try exe := StrLower(WinGetProcessName(hwnd))
            if !exe
                continue
            if (knownExeNames.Length=0 || knownExeNames.Has(exe) || RegExMatch(StrLower(title), "metin|zombie|hl"))
                results.Push({Hwnd: hwnd, Title: title, Exe: exe})
        }
        return results
    }

    static FocusGame(title) {
        if !title
            return false
        win := WinExist(title)
        if !win
            return false
        if !WinActive(title) {
            WinActivate(title)
            WinWaitActive(title, , 0.25)
        }
        return WinActive(title)
    }

    ; Wejścia
    static KeyTap(key, holdMs := 60) {
        Send "{" key " down}"
        Sleep holdMs
        Send "{" key " up}"
    }
    static MouseClickAt(x, y, button := "L", count := 1, speed := 10) {
        MouseMove x, y, speed
        Loop count
            Click button
    }

    ; Kolor/piksele
    static PixelFind(color, x1, y1, x2, y2, variation := 10) {
        if PixelSearch(&fx, &fy, x1, y1, x2, y2, color, variation)
            return {x: fx, y: fy}
        return ""
    }

    ; Screen + OCR
    static ScreenCapture(x1, y1, x2, y2, outFile) {
        width := x2 - x1, height := y2 - y1
        pToken := Gdip_Startup()
        pBitmap := Gdip_BitmapFromScreen(x1 "|" y1 "|" width "|" height)
        Gdip_SaveBitmapToFile(pBitmap, outFile)
        Gdip_DisposeImage(pBitmap)
        Gdip_Shutdown(pToken)
    }
    static OCREx(imagePath, lang:="eng", psm:=7) {
        outBase := StrReplace(imagePath, ".png", "")
        RunWait(Format('tesseract.exe "{1}" "{2}" -l {3} --psm {4}', imagePath, outBase, lang, psm), , "Hide")
        return Trim(FileRead(outBase ".txt", "UTF-8"))
    }
    static OCR(imagePath) {
        return Utils.OCREx(imagePath, "eng", 7)
    }

    ; Targets.ini
    static TargetsSet(section, key, value) => IniWrite(value, Utils.TargetsIniPath, section, key)
    static TargetsGet(section, key, def:="") => IniRead(Utils.TargetsIniPath, section, key, def)

    ; Interaktywne pobieranie
    static PickColorToTargets(section) {
        MsgBox "Najedź na obiekt i naciśnij F1, aby pobrać kolor."
        Hotkey("F1", (*) => {
            MouseGetPos &mx, &my
            PixelGetColor &col, mx, my, "RGB"
            Utils.TargetsSet(section, "Color", col)
            Logger.Log("[Setup] " section " Color=" col)
            Hotkey("F1","Off")
        })
    }
    static PickTargetToTargets(section, App) {
        MsgBox "Najedź na obiekt i naciśnij F2, aby zapisać kolor + OCR."
        Hotkey("F2", (*) => {
            MouseGetPos &mx, &my
            PixelGetColor &col, mx, my, "RGB"
            tmp := A_Temp "\" section "_sample.png"
            Utils.ScreenCapture(mx-60, my-60, mx+60, my+60, tmp)
            text := Utils.OCREx(tmp, App.OCR.Lang, App.OCR.PSM)
            Utils.TargetsSet(section, "Color", col)
            Utils.TargetsSet(section, "OCR", text)
            Logger.Log("[Setup] " section " Color=" col " | OCR=" text)
            Hotkey("F2","Off")
        })
    }

    ; Parser obszaru OCR
    static ParseArea(str) {
        parts := StrSplit(StrReplace(str," ",""), ",")
        return {x1: Integer(parts[1]), y1: Integer(parts[2]), x2: Integer(parts[3]), y2: Integer(parts[4])}
    }

    ; Patrol CSV
    static PatrolSave(path, points) {
        dir := RegExReplace(path, "\

\[^\\]

+$")
        if !DirExist(dir)
            DirCreate dir
        csv := "x,y`n"
        for p in points
            csv .= p.x "," p.y "`n"
        FileDelete(path)
        FileAppend(csv, path, "UTF-8")
    }
    static PatrolLoad(path) {
        if !FileExist(path)
            return []
        data := FileRead(path, "UTF-8")
        lines := StrSplit(Trim(data), "`n")
        pts := []
        for i, line in lines {
            if (i=1 && InStr(line,"x,y"))
                continue
            cols := StrSplit(StrReplace(line," ",""), ",")
            if (cols.Length>=2)
                pts.Push({x: Integer(cols[1]), y: Integer(cols[2])})
        }
        return pts
    }
}
src/Modules/AutoBossy.ahk
ahk
class AutoBossy {
    static _last := 0
    static Init(App) {
        Logger.Log("[AutoBossy] Ready")
        this._last := A_TickCount
    }
    static Update(App) {
        if (A_TickCount - this._last < 800)
            return
        this._last := A_TickCount

        mode := App.Config.Get("Boss","Mode","ocr")
        targetColor := Utils.TargetsGet("Boss","Color","")
        pattern := App.OCR.PatternBoss
        useOCR := App.OCR.Auto

        found := false, pos := ""

        if (mode="color" || mode="both") && targetColor {
            pos := Utils.PixelFind(targetColor, 0, 0, A_ScreenWidth, A_ScreenHeight, 12)
            if pos
                found := true
        }

        if useOCR && (mode="ocr" || (mode="both" && found)) {
            area := Utils.ParseArea(App.OCR.Area)
            tmp := A_Temp "\boss_name.png"
            Utils.ScreenCapture(area.x1, area.y1, area.x2, area.y2, tmp)
            text := Utils.OCREx(tmp, App.OCR.Lang, App.OCR.PSM)
            if !InStr(text, pattern)
                found := false
        }

        if found {
            if IsObject(pos)
                Utils.MouseClickAt(pos.x, pos.y)
            Sleep 120
            Utils.KeyTap(App.Keys.Get("Combat","SkillBoss","2"), 80)
            Logger.Log("[AutoBossy] Engage boss")
        }
    }
}
src/Modules/AutoMetiny.ahk
ahk
class AutoMetiny {
    static _last := 0
    static _i := 1

    static Init(App) {
        Logger.Log("[AutoMetiny] Ready")
        this._last := A_TickCount
        this._i := 1
        if (App.Patrol.Length=0) {
            ; domyślny kwadrat jako rezerwa
            App.Patrol := [{x:600,y:600},{x:900,y:600},{x:900,y:900},{x:600,y:900}]
        }
    }

    static Update(App) {
        if (A_TickCount - this._last < 300)
            return
        this._last := A_TickCount

        mode := App.Config.Get("Metin","Mode","both")
        targetColor := Utils.TargetsGet("Metin","Color","")
        pattern := App.OCR.PatternMetin
        useOCR := App.OCR.Auto

        found := false, pos := ""

        if (mode="color" || mode="both") && targetColor {
            pos := Utils.PixelFind(targetColor, 0, 0, A_ScreenWidth, A_ScreenHeight, 10)
            if pos
                found := true
        }

        if useOCR && (mode="ocr" || (mode="both" && found)) {
            area := Utils.ParseArea(App.OCR.Area)
            tmp := A_Temp "\metin_name.png"
            Utils.ScreenCapture(area.x1, area.y1, area.x2, area.y2, tmp)
            text := Utils.OCREx(tmp, App.OCR.Lang, App.OCR.PSM)
            if !InStr(text, pattern)
                found := false
        }

        if found {
            if IsObject(pos)
                Utils.MouseClickAt(pos.x, pos.y)
            Sleep 120
            Utils.KeyTap(App.Keys.Get("Combat","Attack","space"), 80)
            Logger.Log("[AutoMetiny] Attack metin")
            return
        }

        ; Patrol po zapisanych punktach
        if (App.Patrol.Length>0) {
            pt := App.Patrol[this._i]
            Utils.MouseClickAt(pt.x, pt.y)
            this._i := (this._i >= App.Patrol.Length) ? 1 : (this._i + 1)
            Logger.Log("[AutoMetiny] Patrol -> " pt.x "," pt.y)
        }
    }
}
src/Modules/AutoExp.ahk
ahk
class AutoExp {
    static _last := 0
    static _skills := []
    static _i := 1

    static Init(App) {
        Logger.Log("[AutoExp] Ready")
        this._last := A_TickCount
        this._skills := [
            App.Keys.Get("Skills","Skill1","1"),
            App.Keys.Get("Skills","Skill2","2"),
            App.Keys.Get("Skills","Skill3","3")
        ]
        this._i := 1
    }

    static Update(App) {
        if (A_TickCount - this._last < 500)
            return
        this._last := A_TickCount

        skill := this._skills[this._i]
        Utils.KeyTap(skill, 60)
        Logger.Log("[AutoExp] Use skill: " skill)
        this._i := (this._i >= this._skills.Length) ? 1 : (this._i + 1)
    }
}
config/config.ini
ini
[Game]
WindowTitle=

[Bot]
TickMs=100

[OCR]
Auto=1
Lang=eng
PSM=7
Area=800,50,1100,80
PatternBoss=(BOSS)
PatternMetin=Metin

[Metin]
Mode=both

[Boss]
Mode=ocr
config/keybinds.ini
ini
[Combat]
Attack=space
SkillBoss=2

[Skills]
Skill1=1
Skill2=2
Skill3=3
config/targets.ini
ini
; Tworzone przez UI (Wskaż kolor / Wskaż obiekt)
; [Metin]
; Color=0xFF0000
; OCR=Metin
; [Boss]
; Color=0xAA33FF
; OCR=(BOSS)
config/patrol_metin.csv
csv
x,y
; Plik nadpisywany przez zapisz patrol; przykładowe punkty można dopisać ręcznie:
; 600,600
; 900,600
; 900,900
; 600,900
Szybki start
Zainstaluj AHK v2, GDI+ (Gdip.ahk), Tesseract (w PATH).

Odpal src/BotRunner.ahk (poprosi o admina).

Home: Odśwież → wybierz okno gry → Połącz.

Ustawienia AutoMetiny/Bossy: wybierz tryb, wskaż kolor/obiekt.

OCR: ustaw język, PSM, obszar, wzorce; włącz/wyłącz Auto OCR.

AutoMetiny: nagrywaj patrol (Start, Dodaj punkt F3, Stop), Zapisz/Wczytaj CSV.

Panel: zaznacz moduły, Start (F9). Stop (F10), Esc wyjście.