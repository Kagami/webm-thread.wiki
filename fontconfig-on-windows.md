Для начала берем конфиг библиотеки fontconfig: [[fonts.conf]]
 https://github.com/AlsaAsksMiley/webm-thread-misc/blob/master/fonts.conf
Создаем в папке ffmpeg рядом с bin папку, например, fonts, помещаем туда fonts.conf
Затем в папке fonts создаем папку cache. Она нужна, чтобы при добавлении субтитров ffmpeg добавил используемые шрифты в кэш, а потом доставал их оттуда.
В фонтконфиге необходимо исправить пути до этой папки на свои.

Затем создаем системные переменные (Компьютер-Свойства-Дополнительные параметры системы-Переменные среды).
Пути заменить на свои:
    FC_CONFIG_DIR=D:\Programs\ffmpeg64\fonts
    FC_CONFIG_FILE=D:\Programs\ffmpeg64\fonts.conf
Если с этими переменными ffmpeg всё равно не использует фонтконфиг, то следует попробовать добавить такие переменные:
    FONTCONFIG_PATH=D:\Programs\ffmpeg64\fonts
    FONTCONFIG_FILE=D:\Programs\ffmpeg64\fonts.conf
Удостоверьтесь, что в переменной Path присутствует путь до папки c ffmpeg.exe:
    Path=....;D:\Programs\ffmpeg64\bin
Перезагружаемся. Далее непосредственно о добавлении субтитров:

Для добавления субтитров используются фильтры subtitles или ass.
В последних версиях ffmpeg между ними нет особой разницы.

Например, вырезаем полторы минуты видео начиная с десятой минуты, субтитры внешние:
    ffmpeg -i video.mp4 -ss 10:00 -t 1:30 -c:v libvpx -vf subtitles=subs.ass,scale=640:-1 out.webm
Если субтитры находятся в mkv, то в качестве параметра фильтру subtitles передается название файла:
    ffmpeg -i video.mkv -ss 10:00 -t 1:30 -c:v libvpx -vf subtitles=video.mkv,scale=640:-1 out.webm
Если субтитры зашиты в mkv, но там их идёт несколько потоков, то можно указать нужный:
    ffmpeg -i video.mkv -ss 10:00 -t 1:30 -c:v libvpx -vf subtitles=video.mkv:si=0,scale=640:-1 out.webm
где `si` - номер потока субтитров.

Последние версии ffmpeg умеют вытаскивать из контейнера шрифты.

Старые версии ffmpeg не поддерживают такой параметр, тогда нужно вытаскивать субтитры из контейнера.
Сначала узнаем, какие потоки идут в файле:
    ffmpeg -i file.mkv

Там будет написано что-то типа:
    Stream #0:0(eng): Video: h264 (High), yuv420p, 1280x720, SAR 1:1 DAR 16:9, 23.98 fps,
    23.98 tbr, 1k tbn, 47.95 tbc (default)
    Stream #0:1(rus): Audio: aac, 48000 Hz, stereo, fltp (default)
    Metadata:
    title : Audio Title
    Stream #0:2(eng): Audio: aac, 48000 Hz, stereo, fltp
    Metadata:
    title : Eng_Original
    Stream #0:3(rus): Subtitle: ssa
    Metadata:
    title : Subtitles for movie

Достаем их так:
    ffmpeg -i file.mkv -map 0:3 (это номер потока с субтитрами) -vn -an subs.ass
