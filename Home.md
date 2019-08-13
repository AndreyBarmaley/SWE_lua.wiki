**SWE_Lua** библиотека для быстрой разработки приложений на языке Lua с использованием функционала SWE (SDL Window Engine)

**пример 1:**

```lua
require 'SWE'

local fullscreen = false
local debug = true

local win = SWE.DisplayInit("Lua SWE", 640, 480, fullscreen, debug)
local area = SWE.Window(100, 100, 100, 50)
local frs = SWE.FontRender("terminus.ttf", 14, true)

function win.RenderWindow()
    win:RenderClear(SWE.Color.Silver)
    win:RenderRect(SWE.Color.Red, 0, 0, win.width, win.height)
    return true
end

function win.KeyPressEvent(key)
    if SWE.Key.ESCAPE == key then
        -- close scene, see SWE.MainLoop
        win:SetVisible(false)
        return true
    end
    return false
end

function area.MouseClickEvent(x, y, btn)
    print("mouse click: ", x, y, f)
    return true
end

function area.MouseFocusEvent(f)
    print("focus: ", f)
end

function area.RenderWindow()
    area:RenderClear(SWE.Color.MidnightBlue)
    area:RenderRect(SWE.Color.Yellow, 0, 0, win.width, win.height)
    area:RenderText(frs, "Hello World!", SWE.Color.White, area.width / 2, area.height / 2, SWE.Align.Center, SWE.Align.Center)
    return true
end

SWE.MainLoop(win)
```

получаем такую картинку
[[https://user-images.githubusercontent.com/8620726/62912950-b19c1700-bd79-11e9-85c3-0bae521ffe02.png]]

комментарий к коду
```lua
local win = SWE.Init("Lua SWE", 640, 480, fullscreen, debug)
local area = SWE.Window(100, 100, 100, 50)
local frs = SWE.FontRender("terminus.ttf", 14, true)

```
Переменные **win** и **area** это объект **SWE.Window**, по простому **SWE.Window** это базовая сущность (квадратная область), которая размещается на сцене и получает кучу всяких **events**, у нас определены две для **area** - **MouseClickEvent**, **MouseFocusEvent** и **KeyPressEvent**.

А переменная **frs** это вспомогательный объект **SWE.FontRender**, для рисования текста в методе **area.RenderWindow**.


Функция обработки всех событий:
```lua
SWE.MainLoop(win)
```

Параметром является объект **SWE.Window**, если этот объект получит метод **SetVisible(false)** то функция будет завершена (в данном примене это произойдет при нажатии на клавиатуре **ESCAPE**), в дальнейшем можно очистить первую часть сцены и нарисовать вторую часть, либо при отсутствии кода завершить программу. Так же запускать **SWE.MainLoop** можно несколько раз подряд, например для организации модальных диалогов.



