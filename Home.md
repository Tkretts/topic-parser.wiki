## Основной алгоритм работы программы:

1. По указанному URL отправляется запрос страницы.
2. Страница принимается в ответе, затем представляется в виде XML-структуры.
3. По полученной структуре производится поиск заголовка и контента статьи,
   с учетом указанных для данного сайта настроек в конфигурационном файле,
   либо с учётом настроек, указанных по умолчанию.
4. Полученные текстовые данные обрабатываются и форматируются.
   Каждая ссылка, встречающаяся в тексте, заменяется собственным текстом,
   а также адресом, указанным в квадратных скобках.
   Абзацы и заголовки разделяются пустыми строками. Строки, длина которых
   превышает заданную в конфигурационном файле, переносятся по словам.
5. Обработанный текст заголовка и содержимого статьи сохраняется в текстовом
   файле. Путь до файла автоматически формируется на основе собственной URL.
   Также имеется возможность задать имя начальной папки (по умолчанию 'topics')

## Примеры:
###    Lenta.ru:
*      ./topic_parser.py -u http://lenta.ru/news/2015/05/25/vladivostok/

        topics/lenta.ru/news/2015/05/25/vladivostok.txt
*      ./topic_parser.py -u http://lenta.ru/news/2015/05/25/china/

        topics/lenta.ru/news/2015/05/25/china.txt
*      ./topic_parser.py -u http://lenta.ru/news/2015/05/25/zst_vietnam/

        topics/lenta.ru/news/2015/05/25/zst_vietnam.txt

###    lifenews.ru:
*      ./topic_parser.py -u http://lifenews.ru/news/154444

        topics/lifenews.ru/news/154444.txt
*      ./topic_parser.py -u http://lifenews.ru/news/154449

        topics/lifenews.ru/news/154449.txt
*      ./topic_parser.py -u http://lifenews.ru/news/154453

        topics/lifenews.ru/news/154453.txt

###    gazeta.ru:
*      ./topic_parser.py -u http://www.gazeta.ru/culture/photo/kannskie_prizy_nashli_geroev.shtml

        topics/www.gazeta.ru/culture/photo/kannskie_prizy_nashli_geroev.shtml.txt
*      ./topic_parser.py -u http://www.gazeta.ru/culture/2015/05/24/a_6710265.shtml

        topics/www.gazeta.ru/culture/2015/05/24/a_6710265.shtml.txt
*      ./topic_parser.py -u http://www.gazeta.ru/politics/2015/05/22_a_6701101.shtml

        topics/www.gazeta.ru/politics/2015/05/22_a_6701101.shtml.txt