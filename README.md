<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Chess voting</title>
<meta name="claude:search" content="Командные шахматы с голосованием на девяти языках, со счётчиком игроков онлайн, правилами и жалобами в чате. Игрок выбирает белых или чёрных и голосует за ход своей команды; раз в 24 часа на общей доске делается ход, набравший больше голосов. Тёмная страница с зелёной доской (2D или 3D на выбор), анимациями, таймер, полосы голосов, вкладка с историей всех предложенных ходов, счёт побед. Есть общий чат и отдельные чаты белых и чёрных с никнеймами, где игроки советуют ходы, и тренировка против компьютера. Vote chess, team chess, chess vs computer.">
<link href="https://fonts.googleapis.com/css2?family=Rubik:wght@400;500;700;800&display=swap" rel="stylesheet">
<style>
:root{color-scheme:dark;--bg:#272622;--deep:#1d1c19;--up:#383631;--ink:#f6f4ec;--dim:#bdb8aa;--go:#79ad45;--god:#527a2b;--lt:#edeed3;--dk:#6f9650;--mark:#f4e04d}
*{box-sizing:border-box;min-width:0}
html,body{height:100%}
body{margin:0;background:var(--bg) repeating-conic-gradient(#ffffff06 0 25%,transparent 0 50%) 0 0/96px 96px;color:var(--ink);font:16px/1.5 Rubik,system-ui,sans-serif;overflow-x:clip}
button{font:inherit;color:inherit;border:0;cursor:pointer;min-height:44px;-webkit-tap-highlight-color:transparent}
@property --p{syntax:'<percentage>';inherits:true;initial-value:0%}
:focus-visible{outline:3px solid var(--mark);outline-offset:2px}
[hidden]{display:none!important}
.w{--f:url(#gw);--s:#4a4030;--d:#b3a581;--hi:.9}.b{--f:url(#gb);--s:#0d0c0b;--d:#1d1b19;--hi:.28}
svg.p{display:block;width:100%;height:100%;fill:var(--f);stroke:var(--s);stroke-width:2.6;stroke-linejoin:round;stroke-linecap:round}
.b svg.p,svg.p.b{stroke:#141311}
@media (prefers-reduced-motion:reduce){*,*::before,*::after{animation:none!important;transition:none!important}}
</style>
<script>
// Переводы сайта: язык -> ключ -> текст. {0}, {1} подставляются кодом.
window.LANG_NAMES={"ru": "Русский", "en": "English", "kk": "Қазақша", "es": "Español", "de": "Deutsch", "fr": "Français", "tr": "Türkçe", "pt": "Português", "zh": "中文"};
window.TEXTS={
 "ru": {
  "h1": "За кого играешь?",
  "lead": "Команда голосует за ход. Раз в 24 часа делается самый популярный.",
  "rival": "Соперник",
  "cont": "Продолжить партию",
  "white": "Белые",
  "black": "Чёрные",
  "play": "Играть",
  "nickq": "Какой у тебя никнейм?",
  "nickw": "Он будет виден всем в чате",
  "nickp": "Например, Ферзь777",
  "enter": "Войти в игру",
  "cancel": "Отмена",
  "game": "Партия",
  "voting": "Голосование",
  "tomove": "до хода",
  "fresh": "Начать новую партию",
  "undo": "Вернуть ход",
  "hint": "Подсказка",
  "flip": "Повернуть",
  "resign": "Сдаться",
  "chat": "Чат",
  "teams": "Команды",
  "all": "Общий",
  "say": "Посоветуй ход команде",
  "send": "Отправить",
  "easy": "Лёгкий",
  "medium": "Средний",
  "hard": "Сложный",
  "two": "Вдвоём",
  "pieces": "пешка,конь,слон,ладья,ферзь,король",
  "letters": "К,С,Л,Ф,Кр",
  "v3fail": "3D не запустилось. Ещё раз",
  "v3load": "Загружаю 3D",
  "v2": "Вернуть 2D-доску",
  "v3": "Включить 3D-доску",
  "mate": "Мат",
  "stale": "Пат",
  "fifty": "50 ходов без взятий",
  "three": "Троекратное повторение",
  "insuff": "Не хватает фигур для мата",
  "you": "Ты",
  "comp": "Компьютер",
  "votingNow": "Голосуют",
  "yourteam": "Твоя команда",
  "thinking": "Думает",
  "moving": "Ходит",
  "nomoves": "Здесь появятся ходы",
  "draw": "Ничья",
  "won": "Победили {0}!",
  "check": "Шах!",
  "yourmove": "Твой ход",
  "turn": "Ходят: {0}",
  "home": "На главную",
  "sndon": "Звук включён",
  "sndoff": "Звук выключен",
  "youwon": "Ты победил!",
  "compwon": "Компьютер победил",
  "score": "Счёт: белые {0}, чёрные {1}",
  "again": "Сыграть ещё",
  "look": "Посмотреть доску",
  "promo": "Кем станет пешка?",
  "training": "Тренировка",
  "lead2": "Выбери соперника, потом цвет",
  "back": "Назад к голосованию команд",
  "train": "Потренироваться с компьютером",
  "first": "Ходят первыми",
  "second": "Ходят вторыми",
  "players": "Игроков: {0}",
  "wins": "Побед: {0}",
  "togame": "К партии",
  "over": "Партия окончена",
  "noswap": "Смен нет",
  "sure": "Точно перейти?",
  "switch": "Перейти сюда",
  "join": "Вступить",
  "watch": "Смотреть",
  "swaps": "Твоя команда: {0}. Смен осталось: {1} из {2}",
  "connecting": "Подключаюсь к партии",
  "notstarted": "Партия ещё не началась. Вступи первым!",
  "live": "Голосуют: {0}. До хода {1}",
  "votes": "Голосов: {0}",
  "yourvote": "Твой голос: {0}",
  "pick": "Выбери ход на доске",
  "secret": "Голосов у соперников: {0}. Их варианты увидишь после хода.",
  "novotes": "Голосов пока нет. Если никто не проголосует, отсчёт начнётся заново.",
  "canchange": "Голос можно менять, пока идёт время. При равенстве побеждает ход, предложенный раньше.",
  "lastmove": "Прошлый ход: {0} из {1}.",
  "now": "Сейчас: {0}",
  "moven": "Ход {0}: {1}",
  "oppo": "Соперники ещё выбирают. Их варианты откроются после хода.",
  "nobody": "Пока никто ничего не предложил.",
  "nosaved": "Сыграно {0}. Голоса за этот ход не сохранились.",
  "played": "Сыгран",
  "firstvote": "Первый голос: {0}",
  "older": "Показать более ранние",
  "viewonly": "У тебя доступ только на просмотр. Попроси владельца дать право участвовать.",
  "savefail": "Не получилось сохранить. Попробуй ещё раз.",
  "save": "Сохранить",
  "nshort": "Нужно хотя бы 2 символа",
  "nwait": "Ещё подключаюсь, нажми через секунду",
  "ntaken": "Этот ник уже занят",
  "joining": "Вступаю в команду",
  "creating": "Партия создаётся, нажми ещё раз",
  "watching": "Ты смотришь партию. Голосовать могут участники, которым владелец дал право участвовать.",
  "nick": "Твой ник: {0}. Сменить",
  "choosenick": "Выбрать никнейм",
  "cAll": "Общий чат",
  "cW": "Чат белых",
  "cB": "Чат чёрных",
  "cAllS": "Его читают обе команды",
  "cTeamS": "Соперникам он не показывается",
  "sayall": "Напиши всем",
  "sayno": "Писать могут участники партии",
  "player": "Игрок",
  "del": "Удалить",
  "votefor": "Голосовать за {0}",
  "tip": "Совет: {0}",
  "quiet": "Пока тихо. Напиши первым!",
  "teamquiet": "Здесь команда решает, за что голосовать. Начни первым!",
  "loading": "Загружаю сообщения",
  "call": "Позвать голосовать за {0}",
  "slow": "Не так быстро, подожди пару секунд.",
  "full": "Память чата заполнена. Владелец может удалить старые сообщения.",
  "sendfail": "Сообщение не отправилось. Попробуй ещё раз.",
  "delfail": "Не получилось удалить.",
  "nodb": "Голосование работает, когда сайт открыт в Claude и ты вошёл в аккаунт. Тренировка доступна и так.",
  "noconn": "Не удаётся подключиться к партии. Проверь интернет.",
  "lost": "Связь с партией пропала. Открой сайт заново.",
  "chatdown": "Чат недоступен. Открой сайт заново.",
  "searching": "Ищу хороший ход",
  "try": "Попробуй {0}",
  "suresign": "Точно сдаться?",
  "resigned": "Сдались: {0}",
  "callmsg": "Голосуйте за {0}!",
  "online": "Сейчас онлайн: {0}",
  "total": "Всего игроков было: {0}",
  "lang": "Язык",
  "auto": "Авто",
  "rules": "Правила и данные",
  "r1": "Уважай других. Нельзя оскорблять, угрожать, травить и унижать людей по любому признаку.",
  "r2": "Запрещены призывы к насилию, экстремизм, наркотики, сексуальный контент и всё, что нарушает закон.",
  "r3": "Не публикуй личные данные, ни свои, ни чужие: полное имя, адрес, телефон, пароли.",
  "r4": "Спам, реклама, мошенничество и ссылки запрещены.",
  "r5": "Не выдавай себя за другого человека. Ник не должен быть оскорбительным.",
  "r6": "Участвовать можно с 18 лет: этого требуют условия Claude.",
  "r7": "Увидел нарушение, нажми «Пожаловаться». Владелец может удалить сообщение и заблокировать нарушителя.",
  "r8": "Каждый сам отвечает за свои сообщения. Это независимый проект, он не связан с другими шахматными сайтами.",
  "priv": "Какие данные хранятся",
  "p1": "Ник, сообщения, голоса, команда, дата первого захода, жалобы и технический номер аккаунта.",
  "p2": "Ники, сообщения и голоса доступны всем, кто может открыть сайт. Чаты команд скрыты только на экране.",
  "p3": "Данные нужны только для игры и хранятся в Claude (Anthropic). Шрифты и 3D загружаются с Google Fonts и jsDelivr.",
  "p4": "Кнопка ниже удалит твой ник, сообщения, жалобы и отметку о заходе. Голоса останутся без ника.",
  "agree": "Я прочитал правила и согласен с ними и с хранением данных",
  "readrules": "Прочитать правила",
  "needagree": "Сначала прими правила",
  "close": "Закрыть",
  "report": "Пожаловаться",
  "reported": "Жалоба отправлена, сообщение скрыто",
  "reports": "Жалобы: {0}",
  "ban": "Заблокировать",
  "unban": "Разблокировать",
  "bannedyou": "Ты заблокирован за нарушение правил.",
  "nolinks": "Ссылки, почту и телефоны публиковать нельзя.",
  "nobad": "Такие слова нарушают правила.",
  "nickbad": "Этот ник не подходит, выбери другой",
  "delme": "Удалить мои данные",
  "delsure": "Точно удалить всё?",
  "deleted": "Данные удалены",
  "dismiss": "Отклонить",
  "blocked": "Заблокированные: {0}",
  "noreports": "Жалоб нет",
  "tamper": "Партию изменили в обход правил. Показана последняя честная позиция, голосование на паузе.",
  "restore": "Вернуть честную партию",
  "keepit": "Оставить как сейчас"
 },
 "en": {
  "h1": "Which side are you on?",
  "lead": "Your team votes on each move. Every 24 hours the most popular one is played.",
  "rival": "Opponent",
  "cont": "Continue game",
  "white": "White",
  "black": "Black",
  "play": "Play",
  "nickq": "What's your nickname?",
  "nickw": "Everyone will see it in the chat",
  "nickp": "For example, Queen777",
  "enter": "Enter the game",
  "cancel": "Cancel",
  "game": "Game",
  "voting": "Votes",
  "tomove": "until the move",
  "fresh": "Start a new game",
  "undo": "Undo",
  "hint": "Hint",
  "flip": "Flip board",
  "resign": "Resign",
  "chat": "Chat",
  "teams": "Teams",
  "all": "Everyone",
  "say": "Suggest a move to your team",
  "send": "Send",
  "easy": "Easy",
  "medium": "Medium",
  "hard": "Hard",
  "two": "2 players",
  "pieces": "pawn,knight,bishop,rook,queen,king",
  "letters": "N,B,R,Q,K",
  "v3fail": "3D didn't start. Try again",
  "v3load": "Loading 3D",
  "v2": "Back to 2D board",
  "v3": "Turn on 3D board",
  "mate": "Checkmate",
  "stale": "Stalemate",
  "fifty": "50 moves without a capture",
  "three": "Threefold repetition",
  "insuff": "Not enough pieces to mate",
  "you": "You",
  "comp": "Computer",
  "votingNow": "Voting",
  "yourteam": "Your team",
  "thinking": "Thinking",
  "moving": "To move",
  "nomoves": "Moves will appear here",
  "draw": "Draw",
  "won": "{0} won!",
  "check": "Check!",
  "yourmove": "Your move",
  "turn": "To move: {0}",
  "home": "Home",
  "sndon": "Sound on",
  "sndoff": "Sound off",
  "youwon": "You won!",
  "compwon": "Computer won",
  "score": "Score: White {0}, Black {1}",
  "again": "Play again",
  "look": "View the board",
  "promo": "Promote the pawn to",
  "training": "Practice",
  "lead2": "Pick an opponent, then a colour",
  "back": "Back to team voting",
  "train": "Practice against the computer",
  "first": "Moves first",
  "second": "Moves second",
  "players": "Players: {0}",
  "wins": "Wins: {0}",
  "togame": "Go to game",
  "over": "Game over",
  "noswap": "No switches left",
  "sure": "Switch for sure?",
  "switch": "Switch here",
  "join": "Join",
  "watch": "Watch",
  "swaps": "Your team: {0}. Switches left: {1} of {2}",
  "connecting": "Connecting to the game",
  "notstarted": "The game hasn't started yet. Be the first to join!",
  "live": "Voting: {0}. Next move in {1}",
  "votes": "Votes: {0}",
  "yourvote": "Your vote: {0}",
  "pick": "Pick a move on the board",
  "secret": "Opponents' votes: {0}. You'll see their options after the move.",
  "novotes": "No votes yet. If nobody votes, the countdown restarts.",
  "canchange": "You can change your vote until time runs out. In a tie, the move suggested first wins.",
  "lastmove": "Last move: {0} of {1}.",
  "now": "Now: {0}",
  "moven": "Move {0}: {1}",
  "oppo": "Your opponents are still choosing. Their options open after the move.",
  "nobody": "Nobody has suggested anything yet.",
  "nosaved": "Played {0}. Votes for this move weren't saved.",
  "played": "Played",
  "firstvote": "First vote: {0}",
  "older": "Show earlier moves",
  "viewonly": "You have view-only access. Ask the owner to let you take part.",
  "savefail": "Couldn't save. Try again.",
  "save": "Save",
  "nshort": "At least 2 characters",
  "nwait": "Still connecting, try in a second",
  "ntaken": "This nickname is taken",
  "joining": "Joining the team",
  "creating": "Creating the game, tap again",
  "watching": "You're watching. Only people the owner allows to take part can vote.",
  "nick": "Your nickname: {0}. Change",
  "choosenick": "Choose a nickname",
  "cAll": "Chat for everyone",
  "cW": "White's chat",
  "cB": "Black's chat",
  "cAllS": "Both teams read it",
  "cTeamS": "Not shown to your opponents",
  "sayall": "Write to everyone",
  "sayno": "Only participants can write",
  "player": "Player",
  "del": "Delete",
  "votefor": "Vote for {0}",
  "tip": "Tip: {0}",
  "quiet": "Quiet so far. Write first!",
  "teamquiet": "Your team decides here what to vote for. Start it off!",
  "loading": "Loading messages",
  "call": "Ask others to vote for {0}",
  "slow": "Not so fast, wait a couple of seconds.",
  "full": "Chat storage is full. The owner can delete old messages.",
  "sendfail": "Message not sent. Try again.",
  "delfail": "Couldn't delete.",
  "nodb": "Voting works when the site is open in Claude and you're signed in. Practice works anyway.",
  "noconn": "Can't connect to the game. Check your internet.",
  "lost": "Lost connection to the game. Reopen the site.",
  "chatdown": "Chat is unavailable. Reopen the site.",
  "searching": "Looking for a good move",
  "try": "Try {0}",
  "suresign": "Really resign?",
  "resigned": "Resigned: {0}",
  "callmsg": "Vote for {0}!",
  "online": "Online now: {0}",
  "total": "Players so far: {0}",
  "lang": "Language",
  "auto": "Auto",
  "rules": "Rules and data",
  "r1": "Respect others. No insults, threats, bullying or degrading anyone for any reason.",
  "r2": "No calls for violence, extremism, drugs, sexual content or anything illegal.",
  "r3": "Don't post personal data, yours or anyone else's: full name, address, phone, passwords.",
  "r4": "No spam, ads, scams or links.",
  "r5": "Don't pretend to be someone else. Your nickname must not be offensive.",
  "r6": "You must be 18 or older: Claude's terms require it.",
  "r7": "If you see a violation, tap \"Report\". The owner can delete messages and block people.",
  "r8": "Everyone is responsible for their own messages. This is an independent project, not connected to other chess sites.",
  "priv": "What data is stored",
  "p1": "Nickname, messages, votes, team, date of first visit, reports and a technical account number.",
  "p2": "Nicknames, messages and votes are available to anyone who can open the site. Team chats are only hidden on screen.",
  "p3": "Data is used only for the game and stored in Claude (Anthropic). Fonts and 3D load from Google Fonts and jsDelivr.",
  "p4": "The button below deletes your nickname, messages, reports and visit record. Votes stay without a nickname.",
  "agree": "I've read the rules and agree to them and to data storage",
  "readrules": "Read the rules",
  "needagree": "Accept the rules first",
  "close": "Close",
  "report": "Report",
  "reported": "Report sent, message hidden",
  "reports": "Reports: {0}",
  "ban": "Block",
  "unban": "Unblock",
  "bannedyou": "You are blocked for breaking the rules.",
  "nolinks": "Links, emails and phone numbers aren't allowed.",
  "nobad": "Those words break the rules.",
  "nickbad": "This nickname isn't allowed, pick another",
  "delme": "Delete my data",
  "delsure": "Really delete everything?",
  "deleted": "Data deleted",
  "dismiss": "Dismiss",
  "blocked": "Blocked: {0}",
  "noreports": "No reports",
  "tamper": "The game was changed against the rules. The last fair position is shown and voting is paused.",
  "restore": "Restore the fair game",
  "keepit": "Keep it as it is now"
 },
 "kk": {
  "h1": "Қай жақта ойнайсың?",
  "lead": "Команда жүріске дауыс береді. 24 сағат сайын ең көп дауыс алған жүріс жасалады.",
  "rival": "Қарсылас",
  "cont": "Ойынды жалғастыру",
  "white": "Ақтар",
  "black": "Қаралар",
  "play": "Ойнау",
  "nickq": "Никнеймің қандай?",
  "nickw": "Оны чатта бәрі көреді",
  "nickp": "Мысалы, Уәзір777",
  "enter": "Ойынға кіру",
  "cancel": "Бас тарту",
  "game": "Ойын",
  "voting": "Дауыс беру",
  "tomove": "жүріске дейін",
  "fresh": "Жаңа ойын бастау",
  "undo": "Жүрісті қайтару",
  "hint": "Кеңес",
  "flip": "Аудару",
  "resign": "Берілу",
  "chat": "Чат",
  "teams": "Командалар",
  "all": "Ортақ",
  "say": "Командаға жүріс ұсын",
  "send": "Жіберу",
  "easy": "Оңай",
  "medium": "Орташа",
  "hard": "Қиын",
  "two": "Екеуміз",
  "pieces": "сарбаз,ат,піл,тура,уәзір,патша",
  "letters": "А,П,Т,У,Пт",
  "v3fail": "3D іске қосылмады. Қайтала",
  "v3load": "3D жүктелуде",
  "v2": "2D тақтаға оралу",
  "v3": "3D тақтаны қосу",
  "mate": "Мат",
  "stale": "Пат",
  "fifty": "50 жүріс алусыз өтті",
  "three": "Үш рет қайталану",
  "insuff": "Мат қоюға фигура жетпейді",
  "you": "Сен",
  "comp": "Компьютер",
  "votingNow": "Дауыс беруде",
  "yourteam": "Сенің командаң",
  "thinking": "Ойлануда",
  "moving": "Жүреді",
  "nomoves": "Жүрістер осында шығады",
  "draw": "Тең ойын",
  "won": "{0} жеңді!",
  "check": "Шах!",
  "yourmove": "Сенің жүрісің",
  "turn": "Жүреді: {0}",
  "home": "Басты бет",
  "sndon": "Дыбыс қосулы",
  "sndoff": "Дыбыс өшірулі",
  "youwon": "Сен жеңдің!",
  "compwon": "Компьютер жеңді",
  "score": "Есеп: ақтар {0}, қаралар {1}",
  "again": "Тағы ойнау",
  "look": "Тақтаны көру",
  "promo": "Сарбаз неге айналады?",
  "training": "Жаттығу",
  "lead2": "Қарсыласты, сосын түсті таңда",
  "back": "Командалық дауысқа оралу",
  "train": "Компьютермен жаттығу",
  "first": "Бірінші жүреді",
  "second": "Екінші жүреді",
  "players": "Ойыншылар: {0}",
  "wins": "Жеңістер: {0}",
  "togame": "Ойынға өту",
  "over": "Ойын аяқталды",
  "noswap": "Ауысу қалмады",
  "sure": "Анық ауысасың ба?",
  "switch": "Осында ауысу",
  "join": "Қосылу",
  "watch": "Көру",
  "swaps": "Сенің командаң: {0}. Қалған ауысу: {1} / {2}",
  "connecting": "Ойынға қосылуда",
  "notstarted": "Ойын әлі басталған жоқ. Бірінші болып қосыл!",
  "live": "Дауыс беруде: {0}. Жүріске дейін {1}",
  "votes": "Дауыс: {0}",
  "yourvote": "Сенің дауысың: {0}",
  "pick": "Тақтадан жүріс таңда",
  "secret": "Қарсыластардың дауысы: {0}. Нұсқаларын жүрістен кейін көресің.",
  "novotes": "Әзірге дауыс жоқ. Ешкім дауыс бермесе, уақыт қайта басталады.",
  "canchange": "Уақыт біткенше дауысты өзгертуге болады. Тең болса, бұрын ұсынылған жүріс жеңеді.",
  "lastmove": "Соңғы жүріс: {0} / {1}.",
  "now": "Қазір: {0}",
  "moven": "{0}-жүріс: {1}",
  "oppo": "Қарсыластар әлі таңдап жатыр. Нұсқалары жүрістен кейін ашылады.",
  "nobody": "Әзірге ешкім ештеңе ұсынбады.",
  "nosaved": "{0} ойналды. Бұл жүрістің дауыстары сақталмаған.",
  "played": "Ойналды",
  "firstvote": "Бірінші дауыс: {0}",
  "older": "Бұрынғыларын көрсету",
  "viewonly": "Сен тек көре аласың. Иесінен қатысуға рұқсат сұра.",
  "savefail": "Сақталмады. Қайталап көр.",
  "save": "Сақтау",
  "nshort": "Кемінде 2 таңба керек",
  "nwait": "Әлі қосылуда, бір секундтан кейін бас",
  "ntaken": "Бұл ник бос емес",
  "joining": "Командаға қосылуда",
  "creating": "Ойын құрылуда, қайта бас",
  "watching": "Сен ойынды көріп отырсың. Иесі рұқсат берген қатысушылар ғана дауыс береді.",
  "nick": "Никің: {0}. Өзгерту",
  "choosenick": "Никнейм таңдау",
  "cAll": "Ортақ чат",
  "cW": "Ақтардың чаты",
  "cB": "Қаралардың чаты",
  "cAllS": "Екі команда да оқиды",
  "cTeamS": "Қарсыластарға көрсетілмейді",
  "sayall": "Бәріне жаз",
  "sayno": "Тек қатысушылар жаза алады",
  "player": "Ойыншы",
  "del": "Жою",
  "votefor": "{0} үшін дауыс беру",
  "tip": "Кеңес: {0}",
  "quiet": "Әзірге тыныш. Бірінші болып жаз!",
  "teamquiet": "Команда неге дауыс беруді осында шешеді. Бірінші баста!",
  "loading": "Хабарламалар жүктелуде",
  "call": "{0} үшін дауысқа шақыру",
  "slow": "Асықпа, екі секунд күте тұр.",
  "full": "Чат жады толды. Иесі ескі хабарламаларды жоя алады.",
  "sendfail": "Хабарлама жіберілмеді. Қайталап көр.",
  "delfail": "Жойылмады.",
  "nodb": "Дауыс беру сайт Claude ішінде ашылып, аккаунтқа кіргенде жұмыс істейді. Жаттығу онсыз да қолжетімді.",
  "noconn": "Ойынға қосылу мүмкін емес. Интернетті тексер.",
  "lost": "Ойынмен байланыс үзілді. Сайтты қайта аш.",
  "chatdown": "Чат қолжетімсіз. Сайтты қайта аш.",
  "searching": "Жақсы жүріс іздеуде",
  "try": "{0} жасап көр",
  "suresign": "Анық берілесің бе?",
  "resigned": "Берілді: {0}",
  "callmsg": "{0} үшін дауыс беріңдер!",
  "online": "Қазір онлайн: {0}",
  "total": "Барлық ойыншы: {0}",
  "lang": "Тіл",
  "auto": "Авто",
  "rules": "Ережелер мен деректер",
  "r1": "Басқаларды сыйла. Ешкімді қорлауға, қорқытуға, кемсітуге болмайды.",
  "r2": "Зорлыққа шақыру, экстремизм, есірткі, сексуалдық контент және заңсыз нәрсенің бәріне тыйым салынады.",
  "r3": "Жеке деректерді жариялама: толық аты-жөн, мекенжай, телефон, құпиясөз. Өзіңдікін де, өзгенікін де.",
  "r4": "Спам, жарнама, алаяқтық және сілтемелерге тыйым салынады.",
  "r5": "Өзіңді басқа адам етіп көрсетпе. Ник қорлайтын болмауы керек.",
  "r6": "Қатысу 18 жастан: Claude шарттары осыны талап етеді.",
  "r7": "Бұзушылық көрсең, «Шағымдану» түймесін бас. Иесі хабарламаны жойып, бұзушыны бұғаттай алады.",
  "r8": "Әркім өз хабарламасына өзі жауап береді. Бұл тәуелсіз жоба, басқа шахмат сайттарымен байланысы жоқ.",
  "priv": "Қандай деректер сақталады",
  "p1": "Ник, хабарламалар, дауыстар, команда, алғаш кірген күн, шағымдар және аккаунттың техникалық нөмірі.",
  "p2": "Никтер, хабарламалар мен дауыстар сайтты аша алатын барлық адамға қолжетімді. Команда чаттары тек экранда жасырылған.",
  "p3": "Деректер тек ойынға керек және Claude (Anthropic) ішінде сақталады. Қаріптер мен 3D Google Fonts пен jsDelivr-ден жүктеледі.",
  "p4": "Төмендегі түйме никіңді, хабарламаларыңды, шағымдарыңды және кіру белгісін жояды. Дауыстар никсіз қалады.",
  "agree": "Ережелерді оқыдым, оларға және деректерді сақтауға келісемін",
  "readrules": "Ережелерді оқу",
  "needagree": "Алдымен ережелерді қабылда",
  "close": "Жабу",
  "report": "Шағымдану",
  "reported": "Шағым жіберілді, хабарлама жасырылды",
  "reports": "Шағымдар: {0}",
  "ban": "Бұғаттау",
  "unban": "Бұғаттан шығару",
  "bannedyou": "Ереже бұзғаның үшін бұғатталдың.",
  "nolinks": "Сілтеме, пошта және телефон жариялауға болмайды.",
  "nobad": "Мұндай сөздер ережені бұзады.",
  "nickbad": "Бұл ник жарамайды, басқасын таңда",
  "delme": "Деректерімді жою",
  "delsure": "Бәрін анық жоясың ба?",
  "deleted": "Деректер жойылды",
  "dismiss": "Қабылдамау",
  "blocked": "Бұғатталғандар: {0}",
  "noreports": "Шағым жоқ",
  "tamper": "Ойын ережені айналып өзгертілді. Соңғы әділ позиция көрсетілген, дауыс беру тоқтатылды.",
  "restore": "Әділ ойынды қайтару",
  "keepit": "Қазіргідей қалдыру"
 },
 "es": {
  "h1": "¿Con quién juegas?",
  "lead": "Tu equipo vota cada jugada. Cada 24 horas se juega la más votada.",
  "rival": "Rival",
  "cont": "Continuar partida",
  "white": "Blancas",
  "black": "Negras",
  "play": "Jugar",
  "nickq": "¿Cuál es tu apodo?",
  "nickw": "Todos lo verán en el chat",
  "nickp": "Por ejemplo, Dama777",
  "enter": "Entrar al juego",
  "cancel": "Cancelar",
  "game": "Partida",
  "voting": "Votación",
  "tomove": "para la jugada",
  "fresh": "Empezar otra partida",
  "undo": "Deshacer",
  "hint": "Pista",
  "flip": "Girar",
  "resign": "Rendirse",
  "chat": "Chat",
  "teams": "Equipos",
  "all": "General",
  "say": "Sugiere una jugada",
  "send": "Enviar",
  "easy": "Fácil",
  "medium": "Medio",
  "hard": "Difícil",
  "two": "2 jugadores",
  "pieces": "peón,caballo,alfil,torre,dama,rey",
  "letters": "C,A,T,D,R",
  "v3fail": "El 3D no arrancó. Reintentar",
  "v3load": "Cargando 3D",
  "v2": "Volver al tablero 2D",
  "v3": "Activar tablero 3D",
  "mate": "Jaque mate",
  "stale": "Ahogado",
  "fifty": "50 jugadas sin capturas",
  "three": "Triple repetición",
  "insuff": "Faltan piezas para dar mate",
  "you": "Tú",
  "comp": "Ordenador",
  "votingNow": "Votando",
  "yourteam": "Tu equipo",
  "thinking": "Pensando",
  "moving": "Juega",
  "nomoves": "Aquí aparecerán las jugadas",
  "draw": "Tablas",
  "won": "¡Ganan {0}!",
  "check": "¡Jaque!",
  "yourmove": "Te toca",
  "turn": "Juegan: {0}",
  "home": "Inicio",
  "sndon": "Sonido activado",
  "sndoff": "Sonido apagado",
  "youwon": "¡Has ganado!",
  "compwon": "Gana el ordenador",
  "score": "Marcador: blancas {0}, negras {1}",
  "again": "Jugar otra vez",
  "look": "Ver el tablero",
  "promo": "¿En qué se convierte el peón?",
  "training": "Entrenamiento",
  "lead2": "Elige rival y luego color",
  "back": "Volver a la votación",
  "train": "Entrenar con el ordenador",
  "first": "Juegan primero",
  "second": "Juegan después",
  "players": "Jugadores: {0}",
  "wins": "Victorias: {0}",
  "togame": "A la partida",
  "over": "Partida terminada",
  "noswap": "Sin cambios",
  "sure": "¿Seguro?",
  "switch": "Cambiar aquí",
  "join": "Unirse",
  "watch": "Mirar",
  "swaps": "Tu equipo: {0}. Cambios restantes: {1} de {2}",
  "connecting": "Conectando con la partida",
  "notstarted": "La partida aún no ha empezado. ¡Únete primero!",
  "live": "Votan: {0}. Jugada en {1}",
  "votes": "Votos: {0}",
  "yourvote": "Tu voto: {0}",
  "pick": "Elige una jugada en el tablero",
  "secret": "Votos rivales: {0}. Verás sus opciones tras la jugada.",
  "novotes": "Aún no hay votos. Si nadie vota, la cuenta empieza de nuevo.",
  "canchange": "Puedes cambiar el voto mientras haya tiempo. En empate gana la jugada propuesta antes.",
  "lastmove": "Última jugada: {0} de {1}.",
  "now": "Ahora: {0}",
  "moven": "Jugada {0}: {1}",
  "oppo": "Los rivales aún eligen. Sus opciones se abrirán tras la jugada.",
  "nobody": "Nadie ha propuesto nada todavía.",
  "nosaved": "Se jugó {0}. Los votos no se guardaron.",
  "played": "Jugada",
  "firstvote": "Primer voto: {0}",
  "older": "Mostrar anteriores",
  "viewonly": "Solo puedes mirar. Pide al dueño permiso para participar.",
  "savefail": "No se pudo guardar. Inténtalo de nuevo.",
  "save": "Guardar",
  "nshort": "Mínimo 2 caracteres",
  "nwait": "Conectando, prueba en un segundo",
  "ntaken": "Ese apodo ya está en uso",
  "joining": "Entrando al equipo",
  "creating": "Creando la partida, pulsa otra vez",
  "watching": "Estás mirando. Solo votan quienes tienen permiso del dueño.",
  "nick": "Tu apodo: {0}. Cambiar",
  "choosenick": "Elegir apodo",
  "cAll": "Chat general",
  "cW": "Chat de blancas",
  "cB": "Chat de negras",
  "cAllS": "Lo leen ambos equipos",
  "cTeamS": "No se muestra a los rivales",
  "sayall": "Escribe a todos",
  "sayno": "Solo escriben los participantes",
  "player": "Jugador",
  "del": "Borrar",
  "votefor": "Votar {0}",
  "tip": "Consejo: {0}",
  "quiet": "Todo tranquilo. ¡Escribe primero!",
  "teamquiet": "Aquí el equipo decide qué votar. ¡Empieza tú!",
  "loading": "Cargando mensajes",
  "call": "Pedir votos para {0}",
  "slow": "Más despacio, espera un par de segundos.",
  "full": "El chat está lleno. El dueño puede borrar mensajes antiguos.",
  "sendfail": "No se envió. Inténtalo de nuevo.",
  "delfail": "No se pudo borrar.",
  "nodb": "La votación funciona con el sitio abierto en Claude y la sesión iniciada. El entrenamiento funciona siempre.",
  "noconn": "No se puede conectar. Revisa tu internet.",
  "lost": "Se perdió la conexión. Abre el sitio de nuevo.",
  "chatdown": "Chat no disponible. Abre el sitio de nuevo.",
  "searching": "Buscando una buena jugada",
  "try": "Prueba {0}",
  "suresign": "¿Rendirse de verdad?",
  "resigned": "Se rindieron: {0}",
  "callmsg": "¡Votad {0}!",
  "online": "En línea: {0}",
  "total": "Jugadores en total: {0}",
  "lang": "Idioma",
  "auto": "Auto",
  "rules": "Reglas y datos",
  "r1": "Respeta a los demás. Sin insultos, amenazas, acoso ni humillaciones.",
  "r2": "Prohibido incitar a la violencia, el extremismo, las drogas, el contenido sexual y todo lo ilegal.",
  "r3": "No publiques datos personales tuyos ni ajenos: nombre completo, dirección, teléfono, contraseñas.",
  "r4": "Sin spam, publicidad, estafas ni enlaces.",
  "r5": "No te hagas pasar por otra persona. El apodo no debe ofender.",
  "r6": "Hay que tener 18 años o más: lo exigen los términos de Claude.",
  "r7": "Si ves una infracción, pulsa «Denunciar». El dueño puede borrar mensajes y bloquear.",
  "r8": "Cada uno responde de sus mensajes. Proyecto independiente, sin relación con otros sitios de ajedrez.",
  "priv": "Qué datos se guardan",
  "p1": "Apodo, mensajes, votos, equipo, fecha de la primera visita, denuncias y un número técnico de cuenta.",
  "p2": "Apodos, mensajes y votos están disponibles para quien pueda abrir el sitio. Los chats de equipo solo se ocultan en pantalla.",
  "p3": "Los datos sirven solo para el juego y se guardan en Claude (Anthropic). Las fuentes y el 3D se cargan de Google Fonts y jsDelivr.",
  "p4": "El botón de abajo borra tu apodo, mensajes, denuncias y registro de visita. Los votos quedan sin apodo.",
  "agree": "He leído las reglas y las acepto, junto con el guardado de datos",
  "readrules": "Leer las reglas",
  "needagree": "Primero acepta las reglas",
  "close": "Cerrar",
  "report": "Denunciar",
  "reported": "Denuncia enviada, mensaje oculto",
  "reports": "Denuncias: {0}",
  "ban": "Bloquear",
  "unban": "Desbloquear",
  "bannedyou": "Estás bloqueado por incumplir las reglas.",
  "nolinks": "No se permiten enlaces, correos ni teléfonos.",
  "nobad": "Esas palabras incumplen las reglas.",
  "nickbad": "Ese apodo no vale, elige otro",
  "delme": "Borrar mis datos",
  "delsure": "¿Borrar todo de verdad?",
  "deleted": "Datos borrados",
  "dismiss": "Descartar",
  "blocked": "Bloqueados: {0}",
  "noreports": "No hay denuncias",
  "tamper": "La partida fue alterada sin respetar las reglas. Se muestra la última posición válida y la votación está en pausa.",
  "restore": "Restaurar la partida válida",
  "keepit": "Dejarla como está"
 },
 "de": {
  "h1": "Für wen spielst du?",
  "lead": "Dein Team stimmt über jeden Zug ab. Alle 24 Stunden wird der beliebteste gespielt.",
  "rival": "Gegner",
  "cont": "Partie fortsetzen",
  "white": "Weiß",
  "black": "Schwarz",
  "play": "Spielen",
  "nickq": "Wie ist dein Spitzname?",
  "nickw": "Alle sehen ihn im Chat",
  "nickp": "Zum Beispiel Dame777",
  "enter": "Ins Spiel",
  "cancel": "Abbrechen",
  "game": "Partie",
  "voting": "Abstimmung",
  "tomove": "bis zum Zug",
  "fresh": "Neue Partie starten",
  "undo": "Zurücknehmen",
  "hint": "Tipp",
  "flip": "Drehen",
  "resign": "Aufgeben",
  "chat": "Chat",
  "teams": "Teams",
  "all": "Alle",
  "say": "Schlag deinem Team einen Zug vor",
  "send": "Senden",
  "easy": "Leicht",
  "medium": "Mittel",
  "hard": "Schwer",
  "two": "Zu zweit",
  "pieces": "Bauer,Springer,Läufer,Turm,Dame,König",
  "letters": "S,L,T,D,K",
  "v3fail": "3D startet nicht. Nochmal",
  "v3load": "3D wird geladen",
  "v2": "Zurück zum 2D-Brett",
  "v3": "3D-Brett einschalten",
  "mate": "Schachmatt",
  "stale": "Patt",
  "fifty": "50 Züge ohne Schlagen",
  "three": "Dreifache Wiederholung",
  "insuff": "Zu wenig Figuren zum Matt",
  "you": "Du",
  "comp": "Computer",
  "votingNow": "Stimmt ab",
  "yourteam": "Dein Team",
  "thinking": "Denkt nach",
  "moving": "Am Zug",
  "nomoves": "Hier erscheinen die Züge",
  "draw": "Remis",
  "won": "{0} gewinnt!",
  "check": "Schach!",
  "yourmove": "Du bist am Zug",
  "turn": "Am Zug: {0}",
  "home": "Startseite",
  "sndon": "Ton an",
  "sndoff": "Ton aus",
  "youwon": "Du hast gewonnen!",
  "compwon": "Computer gewinnt",
  "score": "Stand: Weiß {0}, Schwarz {1}",
  "again": "Nochmal spielen",
  "look": "Brett ansehen",
  "promo": "Was wird aus dem Bauern?",
  "training": "Training",
  "lead2": "Wähle Gegner, dann Farbe",
  "back": "Zurück zur Abstimmung",
  "train": "Gegen den Computer üben",
  "first": "Zieht zuerst",
  "second": "Zieht danach",
  "players": "Spieler: {0}",
  "wins": "Siege: {0}",
  "togame": "Zur Partie",
  "over": "Partie beendet",
  "noswap": "Kein Wechsel mehr",
  "sure": "Wirklich wechseln?",
  "switch": "Hierher wechseln",
  "join": "Beitreten",
  "watch": "Zuschauen",
  "swaps": "Dein Team: {0}. Wechsel übrig: {1} von {2}",
  "connecting": "Verbinde mit der Partie",
  "notstarted": "Die Partie hat noch nicht begonnen. Sei der Erste!",
  "live": "Es stimmt ab: {0}. Zug in {1}",
  "votes": "Stimmen: {0}",
  "yourvote": "Deine Stimme: {0}",
  "pick": "Wähle einen Zug auf dem Brett",
  "secret": "Stimmen der Gegner: {0}. Ihre Vorschläge siehst du nach dem Zug.",
  "novotes": "Noch keine Stimmen. Stimmt niemand ab, beginnt die Zeit neu.",
  "canchange": "Du kannst deine Stimme ändern, solange Zeit ist. Bei Gleichstand gewinnt der frühere Vorschlag.",
  "lastmove": "Letzter Zug: {0} von {1}.",
  "now": "Jetzt: {0}",
  "moven": "Zug {0}: {1}",
  "oppo": "Die Gegner wählen noch. Ihre Vorschläge siehst du nach dem Zug.",
  "nobody": "Noch keine Vorschläge.",
  "nosaved": "Gespielt: {0}. Die Stimmen wurden nicht gespeichert.",
  "played": "Gespielt",
  "firstvote": "Erste Stimme: {0}",
  "older": "Frühere anzeigen",
  "viewonly": "Du darfst nur zuschauen. Bitte den Besitzer um Teilnahme.",
  "savefail": "Speichern fehlgeschlagen. Versuch es nochmal.",
  "save": "Speichern",
  "nshort": "Mindestens 2 Zeichen",
  "nwait": "Verbinde noch, gleich nochmal",
  "ntaken": "Dieser Name ist vergeben",
  "joining": "Trete dem Team bei",
  "creating": "Partie wird erstellt, tippe nochmal",
  "watching": "Du schaust zu. Abstimmen darf, wen der Besitzer zulässt.",
  "nick": "Dein Name: {0}. Ändern",
  "choosenick": "Spitznamen wählen",
  "cAll": "Chat für alle",
  "cW": "Chat von Weiß",
  "cB": "Chat von Schwarz",
  "cAllS": "Beide Teams lesen mit",
  "cTeamS": "Wird den Gegnern nicht gezeigt",
  "sayall": "Schreib an alle",
  "sayno": "Nur Teilnehmer können schreiben",
  "player": "Spieler",
  "del": "Löschen",
  "votefor": "Für {0} stimmen",
  "tip": "Tipp: {0}",
  "quiet": "Noch still. Schreib als Erster!",
  "teamquiet": "Hier entscheidet das Team, wofür es stimmt. Fang an!",
  "loading": "Nachrichten werden geladen",
  "call": "Um Stimmen für {0} bitten",
  "slow": "Nicht so schnell, warte kurz.",
  "full": "Der Chat ist voll. Der Besitzer kann alte Nachrichten löschen.",
  "sendfail": "Nicht gesendet. Versuch es nochmal.",
  "delfail": "Löschen fehlgeschlagen.",
  "nodb": "Abstimmen geht, wenn die Seite in Claude offen ist und du angemeldet bist. Training geht immer.",
  "noconn": "Keine Verbindung. Prüfe dein Internet.",
  "lost": "Verbindung verloren. Öffne die Seite neu.",
  "chatdown": "Chat nicht verfügbar. Öffne die Seite neu.",
  "searching": "Suche einen guten Zug",
  "try": "Versuch {0}",
  "suresign": "Wirklich aufgeben?",
  "resigned": "Aufgegeben: {0}",
  "callmsg": "Stimmt für {0}!",
  "online": "Jetzt online: {0}",
  "total": "Spieler insgesamt: {0}",
  "lang": "Sprache",
  "auto": "Auto",
  "rules": "Regeln und Daten",
  "r1": "Respektiere andere. Keine Beleidigungen, Drohungen, Mobbing oder Herabwürdigung.",
  "r2": "Verboten sind Gewaltaufrufe, Extremismus, Drogen, sexuelle Inhalte und alles Illegale.",
  "r3": "Veröffentliche keine persönlichen Daten, weder deine noch fremde: voller Name, Adresse, Telefon, Passwörter.",
  "r4": "Kein Spam, keine Werbung, kein Betrug, keine Links.",
  "r5": "Gib dich nicht als jemand anderes aus. Der Spitzname darf nicht beleidigen.",
  "r6": "Teilnahme ab 18 Jahren: Das verlangen die Bedingungen von Claude.",
  "r7": "Siehst du einen Verstoß, tippe auf „Melden“. Der Besitzer kann Nachrichten löschen und Personen sperren.",
  "r8": "Jeder ist für seine Nachrichten verantwortlich. Unabhängiges Projekt ohne Verbindung zu anderen Schachseiten.",
  "priv": "Welche Daten gespeichert werden",
  "p1": "Spitzname, Nachrichten, Stimmen, Team, Datum des ersten Besuchs, Meldungen und eine technische Kontonummer.",
  "p2": "Namen, Nachrichten und Stimmen sind für alle zugänglich, die die Seite öffnen können. Teamchats sind nur auf dem Bildschirm verborgen.",
  "p3": "Die Daten dienen nur dem Spiel und liegen bei Claude (Anthropic). Schriften und 3D kommen von Google Fonts und jsDelivr.",
  "p4": "Der Knopf unten löscht Spitznamen, Nachrichten, Meldungen und Besuchseintrag. Stimmen bleiben ohne Namen.",
  "agree": "Ich habe die Regeln gelesen und stimme ihnen und der Datenspeicherung zu",
  "readrules": "Regeln lesen",
  "needagree": "Akzeptiere zuerst die Regeln",
  "close": "Schließen",
  "report": "Melden",
  "reported": "Gemeldet, Nachricht ausgeblendet",
  "reports": "Meldungen: {0}",
  "ban": "Sperren",
  "unban": "Entsperren",
  "bannedyou": "Du bist wegen eines Regelverstoßes gesperrt.",
  "nolinks": "Links, E-Mails und Telefonnummern sind nicht erlaubt.",
  "nobad": "Diese Wörter verstoßen gegen die Regeln.",
  "nickbad": "Dieser Name geht nicht, wähle einen anderen",
  "delme": "Meine Daten löschen",
  "delsure": "Wirklich alles löschen?",
  "deleted": "Daten gelöscht",
  "dismiss": "Verwerfen",
  "blocked": "Gesperrt: {0}",
  "noreports": "Keine Meldungen",
  "tamper": "Die Partie wurde regelwidrig verändert. Du siehst die letzte faire Stellung, die Abstimmung pausiert.",
  "restore": "Faire Partie wiederherstellen",
  "keepit": "So lassen"
 },
 "fr": {
  "h1": "Tu joues pour qui ?",
  "lead": "Ton équipe vote pour chaque coup. Toutes les 24 heures, le plus populaire est joué.",
  "rival": "Adversaire",
  "cont": "Continuer la partie",
  "white": "Blancs",
  "black": "Noirs",
  "play": "Jouer",
  "nickq": "Quel est ton pseudo ?",
  "nickw": "Tout le monde le verra dans le chat",
  "nickp": "Par exemple, Dame777",
  "enter": "Entrer dans le jeu",
  "cancel": "Annuler",
  "game": "Partie",
  "voting": "Votes",
  "tomove": "avant le coup",
  "fresh": "Nouvelle partie",
  "undo": "Annuler le coup",
  "hint": "Indice",
  "flip": "Tourner",
  "resign": "Abandonner",
  "chat": "Chat",
  "teams": "Équipes",
  "all": "Général",
  "say": "Propose un coup à ton équipe",
  "send": "Envoyer",
  "easy": "Facile",
  "medium": "Moyen",
  "hard": "Difficile",
  "two": "À deux",
  "pieces": "pion,cavalier,fou,tour,dame,roi",
  "letters": "C,F,T,D,R",
  "v3fail": "La 3D n'a pas démarré. Réessayer",
  "v3load": "Chargement 3D",
  "v2": "Revenir au plateau 2D",
  "v3": "Activer le plateau 3D",
  "mate": "Échec et mat",
  "stale": "Pat",
  "fifty": "50 coups sans prise",
  "three": "Triple répétition",
  "insuff": "Pas assez de pièces pour mater",
  "you": "Toi",
  "comp": "Ordinateur",
  "votingNow": "Au vote",
  "yourteam": "Ton équipe",
  "thinking": "Réfléchit",
  "moving": "Au trait",
  "nomoves": "Les coups apparaîtront ici",
  "draw": "Nulle",
  "won": "Les {0} gagnent !",
  "check": "Échec !",
  "yourmove": "À toi de jouer",
  "turn": "Au trait : {0}",
  "home": "Accueil",
  "sndon": "Son activé",
  "sndoff": "Son coupé",
  "youwon": "Tu as gagné !",
  "compwon": "L'ordinateur gagne",
  "score": "Score : Blancs {0}, Noirs {1}",
  "again": "Rejouer",
  "look": "Voir le plateau",
  "promo": "Le pion devient",
  "training": "Entraînement",
  "lead2": "Choisis l'adversaire, puis la couleur",
  "back": "Retour au vote",
  "train": "S'entraîner contre l'ordinateur",
  "first": "Jouent en premier",
  "second": "Jouent en second",
  "players": "Joueurs : {0}",
  "wins": "Victoires : {0}",
  "togame": "Vers la partie",
  "over": "Partie terminée",
  "noswap": "Plus de changement",
  "sure": "Vraiment changer ?",
  "switch": "Passer ici",
  "join": "Rejoindre",
  "watch": "Regarder",
  "swaps": "Ton équipe : {0}. Changements restants : {1} sur {2}",
  "connecting": "Connexion à la partie",
  "notstarted": "La partie n'a pas commencé. Rejoins en premier !",
  "live": "Au vote : {0}. Coup dans {1}",
  "votes": "Votes : {0}",
  "yourvote": "Ton vote : {0}",
  "pick": "Choisis un coup sur le plateau",
  "secret": "Votes adverses : {0}. Tu verras leurs choix après le coup.",
  "novotes": "Aucun vote. Si personne ne vote, le compte à rebours recommence.",
  "canchange": "Tu peux changer ton vote tant qu'il reste du temps. En cas d'égalité, le coup proposé en premier gagne.",
  "lastmove": "Dernier coup : {0} sur {1}.",
  "now": "Maintenant : {0}",
  "moven": "Coup {0} : {1}",
  "oppo": "Les adversaires choisissent encore. Leurs choix s'ouvriront après le coup.",
  "nobody": "Personne n'a encore rien proposé.",
  "nosaved": "Joué : {0}. Les votes n'ont pas été enregistrés.",
  "played": "Joué",
  "firstvote": "Premier vote : {0}",
  "older": "Voir les précédents",
  "viewonly": "Tu peux seulement regarder. Demande au propriétaire de participer.",
  "savefail": "Échec de l'enregistrement. Réessaie.",
  "save": "Enregistrer",
  "nshort": "Au moins 2 caractères",
  "nwait": "Connexion en cours, réessaie dans une seconde",
  "ntaken": "Ce pseudo est déjà pris",
  "joining": "Entrée dans l'équipe",
  "creating": "Création de la partie, appuie encore",
  "watching": "Tu regardes la partie. Seules les personnes autorisées par le propriétaire votent.",
  "nick": "Ton pseudo : {0}. Changer",
  "choosenick": "Choisir un pseudo",
  "cAll": "Chat général",
  "cW": "Chat des Blancs",
  "cB": "Chat des Noirs",
  "cAllS": "Lu par les deux équipes",
  "cTeamS": "Non montré aux adversaires",
  "sayall": "Écris à tous",
  "sayno": "Seuls les participants peuvent écrire",
  "player": "Joueur",
  "del": "Supprimer",
  "votefor": "Voter {0}",
  "tip": "Conseil : {0}",
  "quiet": "C'est calme. Écris en premier !",
  "teamquiet": "Ici l'équipe décide du vote. Lance-toi !",
  "loading": "Chargement des messages",
  "call": "Appeler à voter {0}",
  "slow": "Pas si vite, attends quelques secondes.",
  "full": "Le chat est plein. Le propriétaire peut supprimer d'anciens messages.",
  "sendfail": "Message non envoyé. Réessaie.",
  "delfail": "Suppression impossible.",
  "nodb": "Le vote marche quand le site est ouvert dans Claude et que tu es connecté. L'entraînement marche toujours.",
  "noconn": "Connexion impossible. Vérifie ton internet.",
  "lost": "Connexion perdue. Rouvre le site.",
  "chatdown": "Chat indisponible. Rouvre le site.",
  "searching": "Recherche d'un bon coup",
  "try": "Essaie {0}",
  "suresign": "Vraiment abandonner ?",
  "resigned": "Abandon : {0}",
  "callmsg": "Votez {0} !",
  "online": "En ligne : {0}",
  "total": "Joueurs au total : {0}",
  "lang": "Langue",
  "auto": "Auto",
  "rules": "Règles et données",
  "r1": "Respecte les autres. Pas d'insultes, de menaces, de harcèlement ni d'humiliation.",
  "r2": "Interdits : appels à la violence, extrémisme, drogues, contenu sexuel et tout ce qui est illégal.",
  "r3": "Ne publie pas de données personnelles, les tiennes ou celles d'autrui : nom complet, adresse, téléphone, mots de passe.",
  "r4": "Pas de spam, de publicité, d'arnaque ni de liens.",
  "r5": "Ne te fais pas passer pour quelqu'un d'autre. Le pseudo ne doit pas être offensant.",
  "r6": "Il faut avoir 18 ans ou plus : les conditions de Claude l'exigent.",
  "r7": "Si tu vois une infraction, appuie sur « Signaler ». Le propriétaire peut supprimer des messages et bloquer.",
  "r8": "Chacun est responsable de ses messages. Projet indépendant, sans lien avec d'autres sites d'échecs.",
  "priv": "Données conservées",
  "p1": "Pseudo, messages, votes, équipe, date de première visite, signalements et numéro technique de compte.",
  "p2": "Pseudos, messages et votes sont accessibles à tous ceux qui peuvent ouvrir le site. Les chats d'équipe sont seulement masqués à l'écran.",
  "p3": "Les données servent uniquement au jeu et sont stockées dans Claude (Anthropic). Polices et 3D viennent de Google Fonts et jsDelivr.",
  "p4": "Le bouton ci-dessous supprime ton pseudo, tes messages, signalements et ta visite. Les votes restent sans pseudo.",
  "agree": "J'ai lu les règles et je les accepte, ainsi que la conservation des données",
  "readrules": "Lire les règles",
  "needagree": "Accepte d'abord les règles",
  "close": "Fermer",
  "report": "Signaler",
  "reported": "Signalé, message masqué",
  "reports": "Signalements : {0}",
  "ban": "Bloquer",
  "unban": "Débloquer",
  "bannedyou": "Tu es bloqué pour non-respect des règles.",
  "nolinks": "Liens, e-mails et téléphones interdits.",
  "nobad": "Ces mots enfreignent les règles.",
  "nickbad": "Ce pseudo ne convient pas, choisis-en un autre",
  "delme": "Supprimer mes données",
  "delsure": "Vraiment tout supprimer ?",
  "deleted": "Données supprimées",
  "dismiss": "Rejeter",
  "blocked": "Bloqués : {0}",
  "noreports": "Aucun signalement",
  "tamper": "La partie a été modifiée hors des règles. La dernière position valable est affichée et le vote est en pause.",
  "restore": "Rétablir la partie valable",
  "keepit": "Laisser tel quel"
 },
 "tr": {
  "h1": "Hangi taraftasın?",
  "lead": "Takımın her hamleyi oylar. 24 saatte bir en çok oy alan oynanır.",
  "rival": "Rakip",
  "cont": "Oyuna devam et",
  "white": "Beyazlar",
  "black": "Siyahlar",
  "play": "Oyna",
  "nickq": "Takma adın ne?",
  "nickw": "Sohbette herkes görecek",
  "nickp": "Örneğin Vezir777",
  "enter": "Oyuna gir",
  "cancel": "Vazgeç",
  "game": "Oyun",
  "voting": "Oylama",
  "tomove": "hamleye kaldı",
  "fresh": "Yeni oyun başlat",
  "undo": "Geri al",
  "hint": "İpucu",
  "flip": "Çevir",
  "resign": "Terk et",
  "chat": "Sohbet",
  "teams": "Takımlar",
  "all": "Genel",
  "say": "Takımına hamle öner",
  "send": "Gönder",
  "easy": "Kolay",
  "medium": "Orta",
  "hard": "Zor",
  "two": "İki kişi",
  "pieces": "piyon,at,fil,kale,vezir,şah",
  "letters": "A,F,K,V,Ş",
  "v3fail": "3D açılmadı. Tekrar dene",
  "v3load": "3D yükleniyor",
  "v2": "2D tahtaya dön",
  "v3": "3D tahtayı aç",
  "mate": "Mat",
  "stale": "Pat",
  "fifty": "50 hamle taş alınmadı",
  "three": "Üç kez tekrar",
  "insuff": "Mat için taş yetersiz",
  "you": "Sen",
  "comp": "Bilgisayar",
  "votingNow": "Oyluyor",
  "yourteam": "Senin takımın",
  "thinking": "Düşünüyor",
  "moving": "Sırada",
  "nomoves": "Hamleler burada görünecek",
  "draw": "Berabere",
  "won": "{0} kazandı!",
  "check": "Şah!",
  "yourmove": "Sıra sende",
  "turn": "Sırada: {0}",
  "home": "Ana sayfa",
  "sndon": "Ses açık",
  "sndoff": "Ses kapalı",
  "youwon": "Kazandın!",
  "compwon": "Bilgisayar kazandı",
  "score": "Skor: beyazlar {0}, siyahlar {1}",
  "again": "Tekrar oyna",
  "look": "Tahtaya bak",
  "promo": "Piyon ne olsun?",
  "training": "Antrenman",
  "lead2": "Önce rakibi, sonra rengi seç",
  "back": "Takım oylamasına dön",
  "train": "Bilgisayara karşı çalış",
  "first": "İlk oynar",
  "second": "İkinci oynar",
  "players": "Oyuncu: {0}",
  "wins": "Galibiyet: {0}",
  "togame": "Oyuna git",
  "over": "Oyun bitti",
  "noswap": "Değişim hakkı bitti",
  "sure": "Geçmek istiyor musun?",
  "switch": "Buraya geç",
  "join": "Katıl",
  "watch": "İzle",
  "swaps": "Takımın: {0}. Kalan değişim: {1} / {2}",
  "connecting": "Oyuna bağlanılıyor",
  "notstarted": "Oyun henüz başlamadı. İlk sen katıl!",
  "live": "Oylayan: {0}. Hamleye {1}",
  "votes": "Oy: {0}",
  "yourvote": "Senin oyun: {0}",
  "pick": "Tahtada bir hamle seç",
  "secret": "Rakip oyları: {0}. Seçeneklerini hamleden sonra görürsün.",
  "novotes": "Henüz oy yok. Kimse oy vermezse süre yeniden başlar.",
  "canchange": "Süre bitene kadar oyunu değiştirebilirsin. Eşitlikte önce önerilen hamle kazanır.",
  "lastmove": "Son hamle: {0} / {1}.",
  "now": "Şimdi: {0}",
  "moven": "Hamle {0}: {1}",
  "oppo": "Rakipler hâlâ seçiyor. Seçenekleri hamleden sonra açılır.",
  "nobody": "Henüz kimse bir şey önermedi.",
  "nosaved": "{0} oynandı. Bu hamlenin oyları kaydedilmedi.",
  "played": "Oynandı",
  "firstvote": "İlk oy: {0}",
  "older": "Öncekileri göster",
  "viewonly": "Yalnızca izleyebilirsin. Katılmak için sahibinden izin iste.",
  "savefail": "Kaydedilemedi. Tekrar dene.",
  "save": "Kaydet",
  "nshort": "En az 2 karakter",
  "nwait": "Bağlanıyor, bir saniye sonra dene",
  "ntaken": "Bu ad alınmış",
  "joining": "Takıma katılıyorsun",
  "creating": "Oyun oluşturuluyor, tekrar bas",
  "watching": "İzliyorsun. Yalnızca sahibinin izin verdiği kişiler oy verebilir.",
  "nick": "Takma adın: {0}. Değiştir",
  "choosenick": "Takma ad seç",
  "cAll": "Genel sohbet",
  "cW": "Beyazların sohbeti",
  "cB": "Siyahların sohbeti",
  "cAllS": "İki takım da okur",
  "cTeamS": "Rakiplere gösterilmez",
  "sayall": "Herkese yaz",
  "sayno": "Yalnızca katılımcılar yazabilir",
  "player": "Oyuncu",
  "del": "Sil",
  "votefor": "{0} için oy ver",
  "tip": "Öneri: {0}",
  "quiet": "Şimdilik sessiz. İlk sen yaz!",
  "teamquiet": "Takım neye oy vereceğine burada karar verir. İlk sen başla!",
  "loading": "Mesajlar yükleniyor",
  "call": "{0} için oy iste",
  "slow": "Yavaş ol, birkaç saniye bekle.",
  "full": "Sohbet dolu. Sahibi eski mesajları silebilir.",
  "sendfail": "Mesaj gönderilemedi. Tekrar dene.",
  "delfail": "Silinemedi.",
  "nodb": "Oylama, site Claude içinde açıkken ve giriş yapmışken çalışır. Antrenman her zaman açık.",
  "noconn": "Oyuna bağlanılamıyor. İnternetini kontrol et.",
  "lost": "Bağlantı koptu. Siteyi yeniden aç.",
  "chatdown": "Sohbet kullanılamıyor. Siteyi yeniden aç.",
  "searching": "İyi bir hamle aranıyor",
  "try": "{0} dene",
  "suresign": "Gerçekten terk mi?",
  "resigned": "Terk etti: {0}",
  "callmsg": "{0} için oy verin!",
  "online": "Şu an çevrimiçi: {0}",
  "total": "Toplam oyuncu: {0}",
  "lang": "Dil",
  "auto": "Otomatik",
  "rules": "Kurallar ve veriler",
  "r1": "Başkalarına saygı göster. Hakaret, tehdit, zorbalık ve aşağılama yasak.",
  "r2": "Şiddet çağrısı, aşırılık, uyuşturucu, cinsel içerik ve yasa dışı her şey yasaktır.",
  "r3": "Kendinin ya da başkasının kişisel verilerini paylaşma: tam ad, adres, telefon, şifre.",
  "r4": "Spam, reklam, dolandırıcılık ve bağlantılar yasak.",
  "r5": "Başkasının kimliğine bürünme. Takma ad hakaret içermemeli.",
  "r6": "Katılmak için en az 18 yaşında olmalısın: Claude şartları bunu ister.",
  "r7": "İhlal görürsen «Şikâyet et»e bas. Site sahibi mesajı silebilir ve kişiyi engelleyebilir.",
  "r8": "Herkes kendi mesajından sorumludur. Bağımsız bir projedir, başka satranç siteleriyle bağlantısı yoktur.",
  "priv": "Hangi veriler saklanır",
  "p1": "Takma ad, mesajlar, oylar, takım, ilk ziyaret tarihi, şikâyetler ve teknik hesap numarası.",
  "p2": "Adlar, mesajlar ve oylar siteyi açabilen herkese açıktır. Takım sohbetleri yalnızca ekranda gizlidir.",
  "p3": "Veriler yalnızca oyun içindir ve Claude'da (Anthropic) saklanır. Yazı tipleri ve 3D, Google Fonts ve jsDelivr'den yüklenir.",
  "p4": "Aşağıdaki düğme takma adını, mesajlarını, şikâyetlerini ve ziyaret kaydını siler. Oylar adsız kalır.",
  "agree": "Kuralları okudum, kuralları ve veri saklamayı kabul ediyorum",
  "readrules": "Kuralları oku",
  "needagree": "Önce kuralları kabul et",
  "close": "Kapat",
  "report": "Şikâyet et",
  "reported": "Şikâyet gönderildi, mesaj gizlendi",
  "reports": "Şikâyetler: {0}",
  "ban": "Engelle",
  "unban": "Engeli kaldır",
  "bannedyou": "Kuralları ihlal ettiğin için engellendin.",
  "nolinks": "Bağlantı, e-posta ve telefon paylaşılamaz.",
  "nobad": "Bu kelimeler kurallara aykırı.",
  "nickbad": "Bu ad uygun değil, başka seç",
  "delme": "Verilerimi sil",
  "delsure": "Hepsi silinsin mi?",
  "deleted": "Veriler silindi",
  "dismiss": "Reddet",
  "blocked": "Engellenenler: {0}",
  "noreports": "Şikâyet yok",
  "tamper": "Oyun kurallara aykırı değiştirildi. Son adil konum gösteriliyor, oylama duraklatıldı.",
  "restore": "Adil oyunu geri getir",
  "keepit": "Böyle bırak"
 },
 "pt": {
  "h1": "De que lado você joga?",
  "lead": "Sua equipe vota em cada lance. A cada 24 horas, o mais votado é jogado.",
  "rival": "Adversário",
  "cont": "Continuar partida",
  "white": "Brancas",
  "black": "Pretas",
  "play": "Jogar",
  "nickq": "Qual é o seu apelido?",
  "nickw": "Todos vão ver no chat",
  "nickp": "Por exemplo, Dama777",
  "enter": "Entrar no jogo",
  "cancel": "Cancelar",
  "game": "Partida",
  "voting": "Votação",
  "tomove": "até o lance",
  "fresh": "Começar nova partida",
  "undo": "Desfazer",
  "hint": "Dica",
  "flip": "Girar",
  "resign": "Desistir",
  "chat": "Chat",
  "teams": "Equipes",
  "all": "Geral",
  "say": "Sugira um lance à equipe",
  "send": "Enviar",
  "easy": "Fácil",
  "medium": "Médio",
  "hard": "Difícil",
  "two": "2 jogadores",
  "pieces": "peão,cavalo,bispo,torre,dama,rei",
  "letters": "C,B,T,D,R",
  "v3fail": "O 3D não abriu. Tentar de novo",
  "v3load": "Carregando 3D",
  "v2": "Voltar ao tabuleiro 2D",
  "v3": "Ativar tabuleiro 3D",
  "mate": "Xeque-mate",
  "stale": "Afogamento",
  "fifty": "50 lances sem captura",
  "three": "Tripla repetição",
  "insuff": "Faltam peças para dar mate",
  "you": "Você",
  "comp": "Computador",
  "votingNow": "Votando",
  "yourteam": "Sua equipe",
  "thinking": "Pensando",
  "moving": "Joga",
  "nomoves": "Os lances aparecem aqui",
  "draw": "Empate",
  "won": "{0} venceram!",
  "check": "Xeque!",
  "yourmove": "Sua vez",
  "turn": "Jogam: {0}",
  "home": "Início",
  "sndon": "Som ligado",
  "sndoff": "Som desligado",
  "youwon": "Você venceu!",
  "compwon": "O computador venceu",
  "score": "Placar: brancas {0}, pretas {1}",
  "again": "Jogar de novo",
  "look": "Ver o tabuleiro",
  "promo": "O peão vira",
  "training": "Treino",
  "lead2": "Escolha o adversário e depois a cor",
  "back": "Voltar à votação",
  "train": "Treinar com o computador",
  "first": "Jogam primeiro",
  "second": "Jogam depois",
  "players": "Jogadores: {0}",
  "wins": "Vitórias: {0}",
  "togame": "Ir à partida",
  "over": "Partida encerrada",
  "noswap": "Sem trocas",
  "sure": "Trocar mesmo?",
  "switch": "Trocar para cá",
  "join": "Entrar",
  "watch": "Assistir",
  "swaps": "Sua equipe: {0}. Trocas restantes: {1} de {2}",
  "connecting": "Conectando à partida",
  "notstarted": "A partida ainda não começou. Entre primeiro!",
  "live": "Votam: {0}. Lance em {1}",
  "votes": "Votos: {0}",
  "yourvote": "Seu voto: {0}",
  "pick": "Escolha um lance no tabuleiro",
  "secret": "Votos dos adversários: {0}. Você verá as opções após o lance.",
  "novotes": "Ainda sem votos. Se ninguém votar, a contagem recomeça.",
  "canchange": "Você pode mudar o voto enquanto houver tempo. No empate, vence o lance sugerido antes.",
  "lastmove": "Último lance: {0} de {1}.",
  "now": "Agora: {0}",
  "moven": "Lance {0}: {1}",
  "oppo": "Os adversários ainda escolhem. As opções abrem após o lance.",
  "nobody": "Ninguém sugeriu nada ainda.",
  "nosaved": "Jogado {0}. Os votos não foram salvos.",
  "played": "Jogado",
  "firstvote": "Primeiro voto: {0}",
  "older": "Mostrar anteriores",
  "viewonly": "Você só pode assistir. Peça ao dono para participar.",
  "savefail": "Não foi possível salvar. Tente de novo.",
  "save": "Salvar",
  "nshort": "Pelo menos 2 caracteres",
  "nwait": "Conectando, tente em um segundo",
  "ntaken": "Esse apelido já existe",
  "joining": "Entrando na equipe",
  "creating": "Criando a partida, toque de novo",
  "watching": "Você está assistindo. Só vota quem o dono autorizou.",
  "nick": "Seu apelido: {0}. Mudar",
  "choosenick": "Escolher apelido",
  "cAll": "Chat geral",
  "cW": "Chat das brancas",
  "cB": "Chat das pretas",
  "cAllS": "As duas equipes leem",
  "cTeamS": "Não aparece para os adversários",
  "sayall": "Escreva a todos",
  "sayno": "Só participantes podem escrever",
  "player": "Jogador",
  "del": "Apagar",
  "votefor": "Votar em {0}",
  "tip": "Dica: {0}",
  "quiet": "Tudo quieto. Escreva primeiro!",
  "teamquiet": "Aqui a equipe decide em que votar. Comece você!",
  "loading": "Carregando mensagens",
  "call": "Pedir votos para {0}",
  "slow": "Calma, espere alguns segundos.",
  "full": "O chat está cheio. O dono pode apagar mensagens antigas.",
  "sendfail": "Não foi enviado. Tente de novo.",
  "delfail": "Não foi possível apagar.",
  "nodb": "A votação funciona com o site aberto no Claude e a conta conectada. O treino funciona sempre.",
  "noconn": "Não foi possível conectar. Verifique a internet.",
  "lost": "Conexão perdida. Abra o site de novo.",
  "chatdown": "Chat indisponível. Abra o site de novo.",
  "searching": "Procurando um bom lance",
  "try": "Tente {0}",
  "suresign": "Desistir mesmo?",
  "resigned": "Desistiram: {0}",
  "callmsg": "Votem em {0}!",
  "online": "Online agora: {0}",
  "total": "Total de jogadores: {0}",
  "lang": "Idioma",
  "auto": "Auto",
  "rules": "Regras e dados",
  "r1": "Respeite os outros. Nada de insultos, ameaças, perseguição ou humilhação.",
  "r2": "Proibidos: incitação à violência, extremismo, drogas, conteúdo sexual e tudo que for ilegal.",
  "r3": "Não publique dados pessoais seus nem de outros: nome completo, endereço, telefone, senhas.",
  "r4": "Sem spam, anúncios, golpes ou links.",
  "r5": "Não se passe por outra pessoa. O apelido não pode ofender.",
  "r6": "É preciso ter 18 anos ou mais: os termos do Claude exigem isso.",
  "r7": "Viu uma infração? Toque em «Denunciar». O dono pode apagar mensagens e bloquear pessoas.",
  "r8": "Cada um responde pelas próprias mensagens. Projeto independente, sem ligação com outros sites de xadrez.",
  "priv": "Quais dados são guardados",
  "p1": "Apelido, mensagens, votos, equipe, data da primeira visita, denúncias e um número técnico da conta.",
  "p2": "Apelidos, mensagens e votos ficam disponíveis a quem puder abrir o site. Os chats de equipe só ficam ocultos na tela.",
  "p3": "Os dados servem só para o jogo e ficam no Claude (Anthropic). Fontes e 3D vêm do Google Fonts e jsDelivr.",
  "p4": "O botão abaixo apaga seu apelido, mensagens, denúncias e registro de visita. Os votos ficam sem apelido.",
  "agree": "Li as regras e concordo com elas e com o armazenamento de dados",
  "readrules": "Ler as regras",
  "needagree": "Aceite as regras primeiro",
  "close": "Fechar",
  "report": "Denunciar",
  "reported": "Denúncia enviada, mensagem oculta",
  "reports": "Denúncias: {0}",
  "ban": "Bloquear",
  "unban": "Desbloquear",
  "bannedyou": "Você foi bloqueado por violar as regras.",
  "nolinks": "Links, e-mails e telefones não são permitidos.",
  "nobad": "Essas palavras violam as regras.",
  "nickbad": "Esse apelido não serve, escolha outro",
  "delme": "Apagar meus dados",
  "delsure": "Apagar tudo mesmo?",
  "deleted": "Dados apagados",
  "dismiss": "Descartar",
  "blocked": "Bloqueados: {0}",
  "noreports": "Sem denúncias",
  "tamper": "A partida foi alterada fora das regras. Aparece a última posição válida e a votação está pausada.",
  "restore": "Restaurar a partida válida",
  "keepit": "Deixar como está"
 },
 "zh": {
  "h1": "你支持哪一方？",
  "lead": "队伍为每步棋投票，每24小时走出得票最多的一步。",
  "rival": "对手",
  "cont": "继续对局",
  "white": "白方",
  "black": "黑方",
  "play": "开始",
  "nickq": "你的昵称是什么？",
  "nickw": "聊天中所有人都能看到",
  "nickp": "例如：皇后777",
  "enter": "进入游戏",
  "cancel": "取消",
  "game": "对局",
  "voting": "投票",
  "tomove": "后走棋",
  "fresh": "开始新对局",
  "undo": "悔棋",
  "hint": "提示",
  "flip": "翻转棋盘",
  "resign": "认输",
  "chat": "聊天",
  "teams": "队伍",
  "all": "公共",
  "say": "向队伍建议一步棋",
  "send": "发送",
  "easy": "简单",
  "medium": "中等",
  "hard": "困难",
  "two": "双人",
  "pieces": "兵,马,象,车,后,王",
  "letters": "N,B,R,Q,K",
  "v3fail": "3D 启动失败，重试",
  "v3load": "正在加载 3D",
  "v2": "返回 2D 棋盘",
  "v3": "开启 3D 棋盘",
  "mate": "将死",
  "stale": "逼和",
  "fifty": "50步未吃子",
  "three": "三次重复局面",
  "insuff": "子力不足以将死",
  "you": "你",
  "comp": "电脑",
  "votingNow": "投票中",
  "yourteam": "你的队伍",
  "thinking": "思考中",
  "moving": "走棋",
  "nomoves": "棋步会显示在这里",
  "draw": "和棋",
  "won": "{0}获胜！",
  "check": "将军！",
  "yourmove": "轮到你了",
  "turn": "走棋方：{0}",
  "home": "主页",
  "sndon": "声音已开",
  "sndoff": "声音已关",
  "youwon": "你赢了！",
  "compwon": "电脑获胜",
  "score": "比分：白方 {0}，黑方 {1}",
  "again": "再来一局",
  "look": "查看棋盘",
  "promo": "兵升变为",
  "training": "练习",
  "lead2": "先选对手，再选颜色",
  "back": "返回队伍投票",
  "train": "与电脑练习",
  "first": "先走",
  "second": "后走",
  "players": "玩家：{0}",
  "wins": "胜场：{0}",
  "togame": "进入对局",
  "over": "对局结束",
  "noswap": "没有换队次数了",
  "sure": "确定换队？",
  "switch": "换到这边",
  "join": "加入",
  "watch": "观看",
  "swaps": "你的队伍：{0}。剩余换队次数：{1}/{2}",
  "connecting": "正在连接对局",
  "notstarted": "对局还没开始，快来第一个加入！",
  "live": "投票方：{0}。{1} 后走棋",
  "votes": "票数：{0}",
  "yourvote": "你的投票：{0}",
  "pick": "在棋盘上选一步棋",
  "secret": "对手票数：{0}。走棋后可看到他们的选项。",
  "novotes": "还没有投票。如果没人投票，倒计时会重新开始。",
  "canchange": "时间结束前可以改票。平票时，先提出的棋步获胜。",
  "lastmove": "上一步：{0}/{1} 票。",
  "now": "现在：{0}",
  "moven": "第 {0} 步：{1}",
  "oppo": "对手还在选择，走棋后公开他们的选项。",
  "nobody": "还没有人提出建议。",
  "nosaved": "走了 {0}。这一步的投票没有保存。",
  "played": "已走",
  "firstvote": "首个投票：{0}",
  "older": "显示更早的",
  "viewonly": "你只能观看。请向所有者申请参与。",
  "savefail": "保存失败，请重试。",
  "save": "保存",
  "nshort": "至少 2 个字符",
  "nwait": "仍在连接，请稍后再试",
  "ntaken": "这个昵称已被使用",
  "joining": "正在加入队伍",
  "creating": "正在创建对局，请再点一次",
  "watching": "你正在观看。只有所有者允许的人才能投票。",
  "nick": "你的昵称：{0}。修改",
  "choosenick": "选择昵称",
  "cAll": "公共聊天",
  "cW": "白方聊天",
  "cB": "黑方聊天",
  "cAllS": "两队都能看到",
  "cTeamS": "不会显示给对手",
  "sayall": "写给所有人",
  "sayno": "只有参与者可以发言",
  "player": "玩家",
  "del": "删除",
  "votefor": "投票给 {0}",
  "tip": "建议：{0}",
  "quiet": "还很安静，来说第一句吧！",
  "teamquiet": "队伍在这里商量投什么，你先来！",
  "loading": "正在加载消息",
  "call": "号召大家投 {0}",
  "slow": "太快了，请等几秒。",
  "full": "聊天空间已满，所有者可以删除旧消息。",
  "sendfail": "消息发送失败，请重试。",
  "delfail": "删除失败。",
  "nodb": "在 Claude 中打开网站并登录后才能投票。练习随时可用。",
  "noconn": "无法连接对局，请检查网络。",
  "lost": "连接已断开，请重新打开网站。",
  "chatdown": "聊天不可用，请重新打开网站。",
  "searching": "正在寻找好棋",
  "try": "试试 {0}",
  "suresign": "真的认输？",
  "resigned": "认输：{0}",
  "callmsg": "请投 {0}！",
  "online": "当前在线：{0}",
  "total": "累计玩家：{0}",
  "lang": "语言",
  "auto": "自动",
  "rules": "规则与数据",
  "r1": "尊重他人。禁止侮辱、威胁、霸凌或贬低任何人。",
  "r2": "禁止煽动暴力、极端主义、毒品、色情内容及一切违法内容。",
  "r3": "不要公布自己或他人的个人信息：全名、地址、电话、密码。",
  "r4": "禁止垃圾信息、广告、诈骗和链接。",
  "r5": "不要冒充他人。昵称不得带有侮辱性。",
  "r6": "必须年满 18 岁：这是 Claude 条款的要求。",
  "r7": "发现违规请点“举报”。所有者可以删除消息并封禁用户。",
  "r8": "每个人对自己的消息负责。本项目独立运营，与其他国际象棋网站无关。",
  "priv": "保存哪些数据",
  "p1": "昵称、消息、投票、队伍、首次访问日期、举报和技术账号编号。",
  "p2": "能打开网站的人都可以获取昵称、消息和投票。队伍聊天只是在屏幕上隐藏。",
  "p3": "数据仅用于游戏，保存在 Claude（Anthropic）。字体和 3D 从 Google Fonts 和 jsDelivr 加载。",
  "p4": "下方按钮会删除你的昵称、消息、举报和访问记录。投票会保留但不带昵称。",
  "agree": "我已阅读并同意规则及数据保存",
  "readrules": "阅读规则",
  "needagree": "请先接受规则",
  "close": "关闭",
  "report": "举报",
  "reported": "已举报，消息已隐藏",
  "reports": "举报：{0}",
  "ban": "封禁",
  "unban": "解除封禁",
  "bannedyou": "你因违反规则被封禁。",
  "nolinks": "不允许发布链接、邮箱和电话。",
  "nobad": "这些词语违反规则。",
  "nickbad": "这个昵称不可用，请换一个",
  "delme": "删除我的数据",
  "delsure": "确定全部删除？",
  "deleted": "数据已删除",
  "dismiss": "忽略",
  "blocked": "已封禁：{0}",
  "noreports": "没有举报",
  "tamper": "对局被违规修改。当前显示最后的有效局面，投票已暂停。",
  "restore": "恢复有效对局",
  "keepit": "保持现状"
 }
};

</script>
<script>
// 3D-доска на three.js r128. create(host, calm) возвращает объект, которым управляет index.html.
// Клетки в формате 0x88: 0 = a8, ряд = s>>4, вертикаль = s&7. Фигуры: белые 1-6, чёрные 9-14.
window.Board3D=function(host,calm){
const T=THREE,cv=document.createElement('canvas');cv.id='gl';
const R=new T.WebGLRenderer({canvas:cv,antialias:true,alpha:true});
R.setPixelRatio(Math.min(2,devicePixelRatio||1));R.outputEncoding=T.sRGBEncoding;R.toneMapping=T.ACESFilmicToneMapping;R.toneMappingExposure=1.0;
R.shadowMap.enabled=true;R.shadowMap.type=T.PCFSoftShadowMap;host.prepend(cv);
const scene=new T.Scene(),cam=new T.PerspectiveCamera(32,1,.1,80);
scene.add(new T.HemisphereLight('#fff4dd','#3b4a2c',.62));
const sun=new T.DirectionalLight('#fff1d6',1.25);sun.position.set(-5,10,4);sun.castShadow=true;sun.shadow.mapSize.set(1024,1024);sun.shadow.bias=-.0006;sun.shadow.normalBias=.02;sun.shadow.radius=3;
Object.assign(sun.shadow.camera,{left:-6.5,right:6.5,top:6.5,bottom:-6.5,near:1,far:24});scene.add(sun);
const rim=new T.PointLight('#9fc4ff',.5,30);rim.position.set(6,5,-7);scene.add(rim);
const flash=new T.PointLight('#ffb040',0,7);scene.add(flash);

// Доска: рисованная текстура и деревянная рама
const X=s=>(s&7)-3.5,Z=s=>(s>>4)-3.5;
function tex(w,draw){const c=document.createElement('canvas');c.width=c.height=w;draw(c.getContext('2d'));const t=new T.CanvasTexture(c);t.encoding=T.sRGBEncoding;t.anisotropy=8;return t}
const grain=(g,x,y,w,h,n,c)=>{g.save();g.beginPath();g.rect(x,y,w,h);g.clip();g.strokeStyle=c;for(let i=0;i<n;i++){const v=y+Math.random()*h;g.globalAlpha=.05+Math.random()*.1;g.lineWidth=1+Math.random()*2;g.beginPath();g.moveTo(x,v);g.bezierCurveTo(x+w/3,v+Math.random()*14-7,x+w*.7,v+Math.random()*14-7,x+w,v);g.stroke()}g.restore()};
const top=tex(1024,g=>{for(let r=0;r<8;r++)for(let f=0;f<8;f++){const d=(r+f)&1;g.fillStyle=d?'#5f8a42':'#ebe6c6';g.fillRect(f*128,r*128,128,128);grain(g,f*128,r*128,128,128,16,d?'#20380f':'#8c7440')}});
const wood=tex(512,g=>{g.fillStyle='#5a3a20';g.fillRect(0,0,512,512);grain(g,0,0,512,512,150,'#1c0e04');grain(g,0,0,512,512,60,'#d39a5c')});
const std=o=>{const m=new T.MeshStandardMaterial(o);m.color.convertSRGBToLinear();m.emissive.convertSRGBToLinear();return m};
const slab=new T.Mesh(new T.BoxGeometry(8.9,.5,8.9),std({map:wood,roughness:.5}));slab.position.y=-.27;slab.receiveShadow=true;scene.add(slab);
const face=new T.Mesh(new T.PlaneGeometry(8,8),std({map:top,color:'#dcdcd2',roughness:.42}));face.rotation.x=-Math.PI/2;face.position.y=.003;face.receiveShadow=true;scene.add(face);
const labels=new T.Group();scene.add(labels);
const letter=(ch,x,z)=>{const m=new T.Mesh(new T.PlaneGeometry(.4,.4),new T.MeshBasicMaterial({transparent:true,map:tex(64,g=>{g.fillStyle='#f3dfb8';g.font='bold 50px sans-serif';g.textAlign='center';g.textBaseline='middle';g.fillText(ch,32,34)})}));m.rotation.order='YXZ';m.rotation.x=-Math.PI/2;m.position.set(x,.001,z);labels.add(m)};
for(let i=0;i<8;i++){letter('abcdefgh'[i],i-3.5,4.22);letter('abcdefgh'[i],i-3.5,-4.22);letter(String(8-i),-4.22,i-3.5);letter(String(8-i),4.22,i-3.5)}
labels.children.forEach(m=>m.position.y=-.015+.002);slab.position.y=-.268;

// Фигуры: точёные тела вращения
const MW=std({color:'#f3e3bd',roughness:.32,metalness:.04}),MB=std({color:'#4a403a',roughness:.28,metalness:.18}),SW=std({color:'#40352a',roughness:.6}),SB=std({color:'#0d0b0a',roughness:.5});
const lathe=p=>new T.LatheGeometry(p.map(a=>new T.Vector2(a[0],a[1])),36);
const FOOT=[[0,0],[.38,0],[.4,.04],[.4,.1],[.36,.15],[.31,.17],[.33,.21],[.31,.26],[.24,.3]];
const ball=r=>new T.SphereGeometry(r,24,16);
const at=(g,x,y,z)=>{g.translate(x,y,z||0);return g};
const G={
1:[lathe([...FOOT,[.16,.4],[.12,.55],[.12,.62],[.21,.65],[.21,.7],[.1,.73],[0,.73]]),at(ball(.2),0,.86)],
3:[lathe([...FOOT,[.17,.42],[.125,.65],[.12,.86],[.23,.9],[.23,.95],[.13,.98],[.2,1.08],[.215,1.18],[.17,1.32],[.07,1.46],[0,1.49]]),at(ball(.07),0,1.53)],
4:[lathe([...FOOT,[.23,.4],[.2,.6],[.2,.78],[.28,.84],[.3,.88],[.3,1.0],[.2,1.0],[.2,.94],[0,.94]])],
5:[lathe([...FOOT,[.19,.42],[.13,.7],[.125,1.0],[.25,1.05],[.25,1.1],[.14,1.14],[.19,1.3],[.28,1.5],[.23,1.5],[.12,1.44],[0,1.5]]),at(ball(.085),0,1.56)],
6:[lathe([...FOOT,[.2,.42],[.14,.7],[.135,1.05],[.26,1.1],[.26,1.15],[.15,1.19],[.2,1.35],[.27,1.52],[.22,1.58],[.08,1.64],[0,1.65]]),at(new T.BoxGeometry(.075,.3,.075),0,1.78),at(new T.BoxGeometry(.23,.075,.075),0,1.81)],
2:[lathe([...FOOT,[.25,.34],[0,.36]])]};
for(let i=0;i<6;i++){const b=new T.BoxGeometry(.12,.13,.1);b.translate(0,1.05,.25);b.rotateY(i*Math.PI/3);G[4].push(b)}
for(let i=0;i<8;i++)G[5].push(at(ball(.05),Math.cos(i*Math.PI/4)*.25,1.52,Math.sin(i*Math.PI/4)*.25));
{const s=new T.Shape();s.moveTo(-.24,.3);s.bezierCurveTo(-.34,.62,-.3,1.04,-.06,1.2);s.lineTo(-.04,1.34);s.lineTo(.07,1.21);s.bezierCurveTo(.16,1.17,.24,1.04,.4,.88);s.bezierCurveTo(.45,.8,.38,.71,.3,.73);s.bezierCurveTo(.22,.77,.15,.78,.07,.77);s.bezierCurveTo(.09,.62,.25,.52,.23,.3);s.closePath();
 const g=new T.ExtrudeGeometry(s,{depth:.16,bevelEnabled:true,bevelThickness:.07,bevelSize:.045,bevelSegments:5,curveSegments:14});g.translate(0,0,-.08);G[2].push(g);
 const m=new T.Shape();m.moveTo(-.25,.4);m.bezierCurveTo(-.42,.7,-.36,1.12,-.09,1.27);m.lineTo(-.08,1.12);m.bezierCurveTo(-.26,1,-.28,.7,-.18,.4);m.closePath();const n=new T.ExtrudeGeometry(m,{depth:.07,bevelEnabled:true,bevelThickness:.02,bevelSize:.02,bevelSegments:2});n.translate(0,0,-.035);G[2].push(n)}
const eye=ball(.028),slot=new T.BoxGeometry(.03,.26,.3);
function piece(p){const o=new T.Group(),k=p&7,b=p>>3,add=(g,m)=>{const x=new T.Mesh(g,m);x.castShadow=x.receiveShadow=true;o.add(x);return x};
 for(const g of G[k])add(g,b?MB:MW);
 if(k===2){for(const z of[-.15,.15])add(eye,b?SB:SW).position.set(.13,1.03,z);o.rotation.y=o.userData.ry=b?-.65:.75}
 if(k===3){const x=add(slot,b?SB:SW);x.position.set(.13,1.27,0);x.rotation.z=-.6}
 o.userData.p=p;o.userData.ry=o.userData.ry||0;scene.add(o);return o}

// Плавные движения
let tw=[],bits=[],last=0,raf=0,until=0,shake=0;const now=()=>performance.now();
const io=x=>x<.5?2*x*x:1-(2-2*x)**2/2,out=x=>1-(1-x)**3,bounce=x=>{const n=7.5625,d=2.75;return x<1/d?n*x*x:x<2/d?n*(x-=1.5/d)*x+.75:x<2.5/d?n*(x-=2.25/d)*x+.9375:n*(x-=2.625/d)*x+.984375};
function run(ms,fn,done,wait=0,who=null){if(calm()){fn(1);done&&done();wake();return}if(wait)fn(0);tw.push({a:now()+wait,ms,fn,done,who});wake()}
function wake(ms=0){until=Math.max(until,now()+ms);if(!raf){last=now();raf=requestAnimationFrame(step)}}
const bitG=new T.TetrahedronGeometry(.07),bitM=[MW,MB,std({color:'#f4c542',emissive:'#a86a00',roughness:.4}),std({color:'#d8c79a',roughness:1})];
function burst(x,y,z,n,m,v){if(calm())return;for(let i=0;i<n;i++){const b=new T.Mesh(bitG,bitM[m]),a=Math.random()*6.283,s=v*(.4+Math.random()*.8);b.position.set(x,y,z);b.scale.setScalar(m===3?.6:.6+Math.random());b.castShadow=m<3;b.userData={v:new T.Vector3(Math.cos(a)*s,m===3?s*.5:s*(.8+Math.random()*1.4),Math.sin(a)*s),l:m===3?.5:1.1+Math.random()*.6};scene.add(b);bits.push(b)}wake()}

// Камера: угол, наклон, расстояние подбирается так, чтобы доска всегда влезала
let az=0,el=1.02,azT=0,elT=1.02;const C=new T.Vector3(),F=[];for(const x of[-4.45,4.45])for(const z of[-4.45,4.45])for(const y of[-.5,0])F.push(new T.Vector3(x,y,z));for(const x of[-3.8,3.8])for(const z of[-3.8,3.8])F.push(new T.Vector3(x,1.75,z));
function place(){const d=new T.Vector3(Math.sin(az)*Math.cos(el),Math.sin(el),Math.cos(az)*Math.cos(el)),r=new T.Vector3(Math.cos(az),0,-Math.sin(az)),u=new T.Vector3().crossVectors(d,r),t=Math.tan(cam.fov*Math.PI/360)*.985;
 // сдвигаем центр по вертикали, пока поля сверху и снизу не сравняются
 let c=0,D=0;for(let k=0;k<6;k++){D=0;for(const p of F){const z=p.dot(d);D=Math.max(D,Math.abs(p.dot(r))/t+z,Math.abs(p.dot(u)-c)/t+z)}let hi=-9,lo=9;for(const p of F){const q=(p.dot(u)-c)/(D-p.dot(d));hi=Math.max(hi,q);lo=Math.min(lo,q)}c+=(hi+lo)/2*D}
 C.copy(u).multiplyScalar(c);cam.position.copy(d).multiplyScalar(D).add(C);if(shake>0){cam.position.x+=(Math.random()-.5)*shake;cam.position.y+=(Math.random()-.5)*shake}cam.up.copy(u);cam.lookAt(C)}
function size(){const w=host.clientWidth;if(!w)return;R.setSize(w,w,false);wake()}
const ro=new ResizeObserver(size);ro.observe(host);

let map=new Map(),sel=-1,chk=-1,on=true,held=null;
function step(){raf=0;if(!on||!cv.isConnected)return;const n=now(),dt=Math.min(.05,(n-last)/1000);last=n;
 const L=tw;tw=[];for(const t of L){const x=(n-t.a)/t.ms;if(x<0){tw.push(t);continue}t.fn(Math.min(1,x));if(x>=1)t.done&&t.done();else tw.push(t)}
 bits=bits.filter(b=>{const u=b.userData;u.l-=dt;if(u.l<=0){scene.remove(b);return false}u.v.y-=9*dt;b.position.addScaledVector(u.v,dt);if(b.position.y<.05&&Math.abs(b.position.x)<4.4&&Math.abs(b.position.z)<4.4){b.position.y=.05;u.v.y*=-.4;u.v.x*=.7;u.v.z*=.7}b.rotation.x+=dt*9;b.rotation.y+=dt*7;b.scale.multiplyScalar(1-dt*.9);return true});
 shake=Math.max(0,shake-dt*.6);const s=calm()?1:1-Math.exp(-dt*5.5);az+=(azT-az)*s;el+=(elT-el)*s;
 const o=map.get(sel);if(o&&!o.userData.busy&&o!==held&&!calm()){o.position.y+=(.32+Math.sin(n/260)*.06-o.position.y)*Math.min(1,dt*12);o.rotation.y=o.userData.ry+Math.sin(n/520)*.35}
 marks.children.forEach(m=>{if(m.userData.k==='to'){const q=1+Math.sin(n/300+m.position.x+m.position.z)*.12;m.scale.set(q,q,1)}if(m.userData.k==='chk')m.material.opacity=.55+Math.sin(n/180)*.25});
 place();R.render(scene,cam);
 if(!calm()&&(sel>=0||chk>=0)||tw.length||bits.length||shake>0||held||n<until||Math.abs(azT-az)>.001||Math.abs(elT-el)>.001)raf=requestAnimationFrame(step)}

// Ход: ладья, слон и ферзь скользят с наклоном, остальные прыгают, конь выше всех с оборотом
function travel(o,s,wait=0,big=true){const a=o.position.clone(),b=new T.Vector3(X(s),0,Z(s)),k=o.userData.p&7,d=Math.hypot(a.x-b.x,a.z-b.z),h=k===2?1.9:k===6||k===1?.55:.4,ry=o.userData.ry,ax=new T.Vector3(b.z-a.z,0,a.x-b.x).normalize(),q=new T.Quaternion(),base=new T.Quaternion().setFromEuler(new T.Euler(0,ry,0));o.userData.busy=true;
 tw=tw.filter(t=>t.who!==o);
 run(d<.2?200:420+d*70,x=>{const e=io(x);o.position.lerpVectors(a,b,e);o.position.y=a.y*(1-e)+Math.sin(Math.PI*e)*h*(d<.2?0:1);const lean=Math.sin(Math.PI*2*e)*-(d<.2?0:.28);o.quaternion.copy(base);if(k===2&&d>.2)o.rotateY(e*Math.PI*2);o.quaternion.premultiply(q.setFromAxisAngle(ax,lean))},()=>{o.position.copy(b);o.rotation.set(0,ry,0);
  if(d>.2&&big){burst(b.x,.06,b.z,12,3,1.6);run(230,x=>{const w=Math.sin(x*Math.PI)*.13;o.scale.set(1+w,1-w,1+w)},()=>{o.scale.set(1,1,1);o.userData.busy=false},0,o)}else o.userData.busy=false},wait,o)}
function fling(o,wait,dir){const a=o.position.clone(),vx=(dir.x||Math.random()-.5)*3.2+(Math.random()-.5)*2,vz=(dir.z||Math.random()-.5)*3.2+(Math.random()-.5)*2,sp=new T.Vector3(vz,0,-vx).normalize();
 run(950,x=>{const t=x*.95;o.position.set(a.x+vx*t,a.y+4.6*t-6.4*t*t,a.z+vz*t);o.quaternion.setFromAxisAngle(sp,t*9);o.scale.setScalar(x>.6?Math.max(.001,1-(x-.6)/.4):1)},()=>scene.remove(o),wait,o);
 setTimeout(()=>{if(calm()||!on)return;burst(a.x,.5,a.z,22,o.userData.p>>3?1:0,2.6);burst(a.x,.5,a.z,8,2,3);shake=.16;flash.position.set(a.x,1,a.z);run(450,x=>flash.intensity=(1-x)*5)},wait)}

const marks=new T.Group();scene.add(marks);const mm={};
const mat=(c,o)=>mm[c+o]||(mm[c+o]=new T.MeshBasicMaterial({color:new T.Color(c).convertSRGBToLinear(),transparent:true,opacity:o,depthWrite:false}));
const sqG=new T.PlaneGeometry(1,1),dotG=new T.CircleGeometry(.17,28),ringG=new T.RingGeometry(.38,.48,40),foG=new T.RingGeometry(.62,.7,4,1,Math.PI/4);
function mark(g,s,m,y,k){const o=new T.Mesh(g,m);o.rotation.x=-Math.PI/2;o.position.set(X(s),y,Z(s));o.userData.k=k;marks.add(o)}
function arrow(f,t,w,c){const a=new T.Vector2(X(f),-Z(f)),b=new T.Vector2(X(t),-Z(t)),L=a.distanceTo(b),h=w*2.1,s=new T.Shape([[0,-w/2],[L-h*1.4,-w/2],[L-h*1.4,-h],[L,0],[L-h*1.4,h],[L-h*1.4,w/2],[0,w/2]].map(p=>new T.Vector2(...p)));
 const o=new T.Mesh(new T.ExtrudeGeometry(s,{depth:.05,bevelEnabled:false}),std({color:c,transparent:true,opacity:.88,roughness:.4,emissive:c,emissiveIntensity:.35}));o.rotation.x=-Math.PI/2;o.rotation.z=Math.atan2(b.y-a.y,b.x-a.x);o.position.set(a.x,.02,-a.y);o.userData.k='arr';marks.add(o)}

const api={
 // Сравнить доску с тем, что стоит, и красиво перевести одно в другое
 sync(b,anim){const gone=[],need=[];for(const[s,o]of map)if(b[s]!==o.userData.p)gone.push(s);for(let s=0;s<120;s++)if(!(s&0x88)&&b[s]&&map.get(s)?.userData.p!==b[s])need.push(s);
  if(need.length>6||gone.length>6){tw=tw.filter(t=>!t.who);for(const o of map.values())scene.remove(o);map=new Map();let i=0;for(let s=0;s<120;s++)if(!(s&0x88)&&b[s]){const o=piece(b[s]);o.position.set(X(s),0,Z(s));map.set(s,o);o.userData.busy=true;const r=o.userData.ry;run(900,x=>{o.position.y=(1-bounce(x))*7;o.rotation.y=r+(1-out(x))*4},()=>{o.userData.busy=false},120+i++*32,o)}
   if(!calm())az=azT-1.1;return}
  const lift=gone.map(s=>[s,map.get(s)]);lift.forEach(([s])=>map.delete(s));const moved=[];
  for(const s of need){let i=lift.findIndex(([,o])=>o.userData.p===b[s]),o;if(i<0){i=lift.findIndex(([q,o])=>o.userData.p>>3===b[s]>>3&&q!==s);if(i>=0){o=piece(b[s]);o.position.copy(lift[i][1].position);scene.remove(lift[i][1]);tw=tw.filter(t=>t.who!==lift[i][1]);burst(X(s),.8,Z(s),24,2,2.6);flash.position.set(X(s),1.5,Z(s));run(700,x=>flash.intensity=(1-x)*7)}else{o=piece(b[s]);o.position.set(X(s),0,Z(s));run(350,x=>o.scale.setScalar(Math.max(.001,out(x))),null,0,o);map.set(s,o);continue}}else o=lift[i][1];
   lift.splice(i,1);map.set(s,o);moved.push([o,s])}
  const dir={x:0,z:0};if(moved[0]){const[o,s]=moved[0];dir.x=Math.sign(Math.round(X(s)-o.position.x));dir.z=Math.sign(Math.round(Z(s)-o.position.z));const d=Math.hypot(X(s)-o.position.x,Z(s)-o.position.z);for(const[,q]of lift)fling(q,calm()?0:d<.6?0:(420+d*70)*.72,dir);lift.length=0}
  for(const[,o]of lift)run(250,x=>o.scale.setScalar(Math.max(.001,1-x)),()=>scene.remove(o),0,o);
  moved.forEach(([o,s],i)=>travel(o,s,i*140));
  for(const[s,o]of map)if(!o.userData.busy&&o!==held&&s!==sel&&(Math.hypot(o.position.x-X(s),o.position.z-Z(s))>.02||o.position.y>.01))travel(o,s,0,false);wake(100)},
 // Подсветка клеток и стрелки голосов
 paint(m){const old=sel;sel=m.sel;chk=m.chk;if(old!==sel){const o=map.get(old);if(o&&!o.userData.busy)travel(o,old,0,false)}
  marks.children.forEach(o=>{if(o.userData.k==='arr'){o.geometry.dispose();o.material.dispose()}});marks.clear();
  for(const s of m.last)mark(sqG,s,mat('#f4e04d',.45),.006);for(const s of m.hint)mark(sqG,s,mat('#3fa9d8',.6),.008);if(sel>=0)mark(sqG,sel,mat('#f4e04d',.6),.009);if(chk>=0)mark(sqG,chk,mat('#ff2a18',.7),.01,'chk');if(m.focus>=0)mark(foG,m.focus,mat('#ffffff',.95),.014);
  for(const[s,full]of m.to)mark(full?ringG:dotG,s,mat(full?'#e2683c':'#24420f',full?.85:.6),.012,'to');for(const a of m.arrows)arrow(...a);wake(100)},
 check(s){const o=map.get(s);if(o&&!calm()){run(600,x=>{if(!o.userData.busy)o.rotation.z=Math.sin(x*28)*.16*(1-x)},()=>{o.rotation.z=0},650);setTimeout(()=>shake=.08,650)}},
 // Конец партии: король проигравших падает, победители прыгают
 finale(w){if(calm())return;for(const[s,o]of map){const p=o.userData.p;if(p>>3===w){for(let i=0;i<3;i++)run(480,x=>{o.position.y=Math.sin(Math.PI*x)*.55;o.rotation.y=o.userData.ry+x*Math.PI*2},null,1000+i*560+(s&7)*50,o)}else if((p&7)===6)run(900,x=>{o.rotation.z=bounce(x)*1.45;o.position.y=bounce(x)*.3},null,800,o)}},
 turn(f,now){const t=f?Math.PI:0;azT=t;elT=1.02;labels.children.forEach(m=>m.rotation.y=t);if(now||calm()){az=azT;el=elT}wake(50)},
 orbit(dx,dy){azT-=dx*.008;elT=Math.max(.35,Math.min(1.5,elT+dy*.006));wake(50)},
 pick(x,y){const r=cv.getBoundingClientRect(),v=new T.Vector2((x-r.left)/r.width*2-1,1-(y-r.top)/r.height*2),c=new T.Raycaster();cam.updateMatrixWorld();c.setFromCamera(v,cam);let cell=-1,pc=-1,pt=new T.Vector3();
  if(c.ray.intersectPlane(new T.Plane(new T.Vector3(0,1,0),0),pt)){const f=Math.floor(pt.x+4),q=Math.floor(pt.z+4);if(f>=0&&f<8&&q>=0&&q<8)cell=q*16+f}
  const h=c.intersectObjects([...map.values()].filter(o=>o!==held),true)[0];if(h)for(const[s,o]of map)if(o===h.object.parent)pc=s;return{cell,pc,pt}},
 hold(s,x,y){const o=map.get(s);if(!o)return;held=o;tw=tw.filter(t=>t.who!==o);o.userData.busy=false;const p=api.pick(x,y).pt;const dx=p.x-o.position.x;o.position.set(Math.max(-5,Math.min(5,p.x)),.45,Math.max(-5,Math.min(5,p.z)));o.rotation.z=Math.max(-.4,Math.min(.4,-dx*1.5));wake()},
 drop(){if(held){held.rotation.set(0,held.userData.ry,0);held=null}wake(50)},
 screen(s){const v=new T.Vector3(X(s),.5,Z(s)).project(cam),r=cv.getBoundingClientRect();return[r.left+(v.x+1)/2*r.width,r.top+(1-v.y)/2*r.height]},
 show(v){on=v;if(v){size();wake(300)}},forget(){tw=[];for(const o of map.values())scene.remove(o);for(const b of bits)scene.remove(b);bits=[];map=new Map()},canvas:cv};
size();return api};

</script>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true"><defs><linearGradient id="gw" x1="0" x2="1"><stop offset="0" stop-color="#d9cfb4"/><stop offset="0.28" stop-color="#fffdf5"/><stop offset="0.6" stop-color="#f3ecd8"/><stop offset="1" stop-color="#b9ab88"/></linearGradient><linearGradient id="gb" x1="0" x2="1"><stop offset="0" stop-color="#33302c"/><stop offset="0.28" stop-color="#77716a"/><stop offset="0.6" stop-color="#45413c"/><stop offset="1" stop-color="#1b1917"/></linearGradient><symbol id="P1" viewBox="0 0 100 100"><ellipse cx="53" cy="94" rx="33" ry="4.500" fill="#000" opacity=".28" stroke="none"/><path d="M42 48C43 62 38 70 31 77H69C62 70 57 62 58 48z"/><rect x="28" y="75" width="44" height="9" rx="4.500"/><path d="M21 91q0-8 8-8.500h42q8 .5 8 8.500 0 3.500-4 3.500H25q-4 0-4-3.500z"/><path d="M27 88h24" fill="none" stroke="#fff" stroke-width="2.200" opacity="var(--hi)"/><rect x="35" y="42" width="30" height="7" rx="3.500"/><circle cx="50" cy="29" r="14.500"/><path d="M41 28a9.500 9.500 0 0 1 6-8" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/><path d="M46.500 53c0 8-2 14-5 19" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/></symbol><symbol id="P2" viewBox="0 0 100 100"><ellipse cx="53" cy="94" rx="33" ry="4.500" fill="#000" opacity=".28" stroke="none"/><path d="M32 78C32 63 40 57 47 48 42 51 38 51 34 55 30 59 24 57 22 52 20.500 48 23 45 25 42L32 29 31 11 43 20C62 19 75 36 73 60 73 67 72 72 70 78z"/><path d="M50 21C63 28 68 43 66 68M46 27C57 34 60 46 58 60" fill="none" stroke="var(--d)" stroke-width="3.500"/><circle cx="38.500" cy="32" r="2.800" fill="var(--s)" stroke="none"/><path d="M26 50l3-1.500" fill="none"/><path d="M36 20l1 7M40 62c-2 4-3 7-3 11" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/><rect x="28" y="75" width="44" height="9" rx="4.500"/><path d="M21 91q0-8 8-8.500h42q8 .5 8 8.500 0 3.500-4 3.500H25q-4 0-4-3.500z"/><path d="M27 88h24" fill="none" stroke="#fff" stroke-width="2.200" opacity="var(--hi)"/></symbol><symbol id="P3" viewBox="0 0 100 100"><ellipse cx="53" cy="94" rx="33" ry="4.500" fill="#000" opacity=".28" stroke="none"/><path d="M42 56C42 66 37 72 30 77H70C63 72 58 66 58 56z"/><rect x="28" y="75" width="44" height="9" rx="4.500"/><path d="M21 91q0-8 8-8.500h42q8 .5 8 8.500 0 3.500-4 3.500H25q-4 0-4-3.500z"/><path d="M27 88h24" fill="none" stroke="#fff" stroke-width="2.200" opacity="var(--hi)"/><path d="M50 15C38 24 32 33 32 41c0 6 4 10 8 12h20c4-2 8-6 8-12 0-8-6-17-18-26z"/><path d="M57 25L48 38" fill="none" stroke-width="3.500"/><rect x="33" y="51" width="34" height="7" rx="3.500"/><circle cx="50" cy="11.500" r="5"/><path d="M38 42c0-6 3-11 7-15" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/><path d="M46.500 61c-1 5-3 9-6 12" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/></symbol><symbol id="P4" viewBox="0 0 100 100"><ellipse cx="53" cy="94" rx="33" ry="4.500" fill="#000" opacity=".28" stroke="none"/><path d="M37 40C38 58 35 70 30 77H70C65 70 62 58 63 40z"/><rect x="28" y="75" width="44" height="9" rx="4.500"/><path d="M21 91q0-8 8-8.500h42q8 .5 8 8.500 0 3.500-4 3.500H25q-4 0-4-3.500z"/><path d="M27 88h24" fill="none" stroke="#fff" stroke-width="2.200" opacity="var(--hi)"/><path d="M27 13h11v8h7v-8h10v8h7v-8h11v19l-7 8H34l-7-8z"/><path d="M29 30h42" fill="none" stroke="var(--d)" stroke-width="2.500"/><rect x="32" y="38" width="36" height="6" rx="3"/><path d="M32 17v9" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/><path d="M43 48c0 11-1 18-3 24" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/></symbol><symbol id="P5" viewBox="0 0 100 100"><ellipse cx="53" cy="94" rx="33" ry="4.500" fill="#000" opacity=".28" stroke="none"/><path d="M40 54C40 66 36 72 29 77H71C64 72 60 66 60 54z"/><rect x="28" y="75" width="44" height="9" rx="4.500"/><path d="M21 91q0-8 8-8.500h42q8 .5 8 8.500 0 3.500-4 3.500H25q-4 0-4-3.500z"/><path d="M27 88h24" fill="none" stroke="#fff" stroke-width="2.200" opacity="var(--hi)"/><path d="M23 20L36 36 38.500 14 50 33 61.500 14 64 36 77 20 68 51H32z"/><path d="M34 44h32" fill="none" stroke="var(--d)" stroke-width="2.500"/><rect x="30" y="49" width="40" height="7" rx="3.500"/><circle cx="22" cy="17" r="4.500"/><circle cx="38.5" cy="11" r="4.500"/><circle cx="61.5" cy="11" r="4.500"/><circle cx="78" cy="17" r="4.500"/><path d="M31 34l3 8" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/><path d="M45 59c-1 6-3 10-6 14" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/></symbol><symbol id="P6" viewBox="0 0 100 100"><ellipse cx="53" cy="94" rx="33" ry="4.500" fill="#000" opacity=".28" stroke="none"/><path d="M40 54C40 66 36 72 29 77H71C64 72 60 66 60 54z"/><rect x="28" y="75" width="44" height="9" rx="4.500"/><path d="M21 91q0-8 8-8.500h42q8 .5 8 8.500 0 3.500-4 3.500H25q-4 0-4-3.500z"/><path d="M27 88h24" fill="none" stroke="#fff" stroke-width="2.200" opacity="var(--hi)"/><path d="M46 4h8v6.500h7v7h-7V28h-8V17.500h-7v-7h7z"/><path d="M50 26C44 26 32 27 27 33 26 42 31 46 34 51H66C69 46 74 42 73 33 68 27 56 26 50 26z"/><path d="M50 30v14M32 42q18-7 36 0" fill="none" stroke="var(--d)" stroke-width="2.500"/><rect x="30" y="49" width="40" height="7" rx="3.500"/><path d="M33 37c1-2 4-4 8-5" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/><path d="M45 59c-1 6-3 10-6 14" fill="none" stroke="#fff" stroke-width="3" opacity="var(--hi)"/></symbol></defs></svg>

<style>
#start{min-height:100%;display:flex;flex-direction:column}
#start header{padding:22px 16px 18px;text-align:center}
h1{font-size:clamp(32px,7vw,48px);line-height:1.05;font-weight:800;margin:0 0 6px;text-wrap:balance}
#start header p{margin:0;color:var(--dim)}
.modes{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:4px;max-width:520px;margin:16px auto 0;background:var(--deep);padding:4px;border-radius:12px}
.modes button{background:none;border-radius:9px;color:var(--dim);font-weight:500;font-size:15px;padding:0 2px}
.modes button[aria-pressed=true]{background:var(--up);color:var(--ink)}
.teams{flex:1;display:grid;grid-template-columns:1fr 1fr;min-height:380px}
.team{position:relative;overflow:hidden;display:flex;flex-direction:column;align-items:center;justify-content:flex-end;padding:20px 12px 26px;text-align:center}
.team.w{background:var(--lt);color:#262520}
.team.b{background:#4d6f34;color:#fff}
.team::before{content:"";position:absolute;inset:auto -60% 0;height:62%;background:repeating-conic-gradient(var(--c) 0 25%,transparent 0 50%) 50% 100%/96px 96px;transform-origin:50% 100%;transform:perspective(420px) rotateX(58deg);animation:floor 9s linear infinite;}
.team.w::before{--c:#d9dcb4}.team.b::before{--c:#42612c}
.team>*{position:relative}
.team .art{width:min(125%,52vh,460px);flex:none;aspect-ratio:1;margin:auto -20% 0;transition:transform .25s;filter:none}
.team .art svg{stroke-width:1.6;animation:bob 4s ease-in-out infinite alternate}.team.b .art svg{animation-delay:-2s}@keyframes bob{from{transform:perspective(700px) rotateY(-24deg)}to{transform:perspective(700px) translateY(-5%) rotateY(24deg)}}@keyframes floor{to{background-position:50% calc(100% + 96px)}}.team:active .art{transform:scale(.94)}
.team:hover .art{transform:translateY(-10px)}
.team b{font-size:clamp(24px,5.500vw,40px);line-height:1.1;font-weight:800}
.team small{font-size:15px;margin:4px 0 12px}
.team i{font-style:normal;font-weight:700;background:var(--deep);color:#fff;border-radius:10px;padding:11px 20px}
.topbar{display:flex;flex-wrap:wrap;gap:8px 12px;align-items:center;justify-content:space-between;margin-bottom:18px;max-width:1100px;margin-inline:auto}
#guard{position:sticky;top:0;z-index:40;background:#a3220f;color:#fff;padding:10px 16px;display:flex;flex-wrap:wrap;gap:8px 12px;align-items:center;justify-content:center;font-size:15px}#guard button{background:#fff;color:#5e1006;border-radius:8px;padding:0 14px;font-weight:700}
.brand{font-size:20px;font-weight:800;line-height:1.2}
#lang{font:inherit;font-size:16px;min-height:44px;max-width:60vw;margin-left:auto;background:var(--up);color:var(--ink);border:0;border-radius:10px;padding:0 10px}
.onl{display:inline-flex;flex-wrap:wrap;gap:0 12px;text-align:left;font-size:14px;color:var(--dim);line-height:1.4}.onl b{color:var(--ink);font-weight:500}.onl b::before{content:"";display:inline-block;width:9px;height:9px;border-radius:50%;background:#7ee04a;margin-right:6px;animation:blink 1.6s ease-in-out infinite alternate}@keyframes blink{to{opacity:.35}}
#start header #live{color:var(--ink);font-weight:500;margin-top:8px;min-height:24px}
.team small{min-height:45px}.team:disabled{cursor:default}.team:disabled i{background:none;color:inherit}
#rl{background:var(--deep);width:100%;color:var(--dim);text-decoration:underline;font-size:15px;min-height:48px}
#train{background:var(--deep);width:100%;font-weight:500;min-height:56px}
#cont{display:block;margin:14px auto 0;background:var(--go);color:#14200a;box-shadow:0 4px 0 var(--god);font-weight:700;border-radius:10px;padding:0 22px}
</style>
<div id="guard" role="alert" hidden><span id="gt"></span><button id="g1"></button><button id="g2"></button></div>
<main id="start">
<header><div class="topbar"><strong class="brand">Chess voting</strong><span class="onl" hidden></span><select id="lang"></select></div><h1 id="h1">Which side are you on?</h1><p id="lead">Your team votes on each move. Every 24 hours the most popular one is played.</p><p id="live" role="status"></p><p id="swaps" hidden></p>
<div class="modes" id="modes" hidden role="group" aria-label="Opponent"></div>
<button id="cont" hidden>Continue game</button></header>
<div class="teams">
<button class="team w" data-side="0"><span class="art"><svg class="p"><use href="#P6"/></svg></span><b>White</b><small id="sw"></small><i>Play</i></button>
<button class="team b" data-side="1"><span class="art"><svg class="p"><use href="#P6"/></svg></span><b>Black</b><small id="sb"></small><i>Play</i></button>
</div>
<button id="train"></button>
<button id="rl"></button>
</main>

<div class="ask" id="ask" hidden><form class="card" id="nf"><h2>What's your nickname?</h2><p id="nw">Everyone will see it in the chat</p><input id="nick" maxlength="16" autocomplete="off" autocapitalize="off" spellcheck="false" aria-labelledby="nw" placeholder="For example, Queen777"><label class="ag"><input type="checkbox" id="agree"><span id="agt"></span></label><button type="button" class="flat" id="rr"></button><p id="ne" role="alert"></p><button class="main" id="nok">Enter the game</button><button type="button" class="flat" id="nno">Cancel</button></form></div>
<div class="ask" id="rules" hidden role="dialog" aria-labelledby="rt"><div class="card wide"><h2 id="rt"></h2><ol id="rb"></ol><h3 id="pt"></h3><ul id="pb"></ul><div id="mod"></div><p id="rm" role="status"></p><button class="main" id="rc"></button><button class="flat" id="dm" hidden></button></div></div>
<style>
.wide{width:min(100%,620px)!important;max-height:calc(100dvh - 32px);overflow-y:auto;text-align:left!important}.wide ol,.wide ul{padding-left:22px;margin:14px 0}.wide li{margin-bottom:8px;font-size:15px;line-height:1.45}.wide h3{margin:18px 0 0;font-size:19px}.wide .flat{text-align:center}
#rules{z-index:60}.ag{display:flex;gap:10px;text-align:left;font-size:15px;line-height:1.35;margin:14px 0 0;cursor:pointer}.ag input{width:24px;height:24px;flex:none;accent-color:var(--god);margin:0}#rr{min-height:40px;color:#3c5f1d}
#mod .rp{background:#e6e1d3;border-radius:10px;padding:10px 12px;margin-top:8px;font-size:15px;overflow-wrap:anywhere}#mod .rp div{display:flex;flex-wrap:wrap;gap:6px;margin-top:8px}#mod .rp button{background:#3a3833;color:#fff;border-radius:8px;padding:0 12px;font-size:14px}#mod .rp button.red{background:#a3220f}
.m footer{display:flex;gap:4px 12px;flex-wrap:wrap}.m footer:empty{display:none}
.ask{position:fixed;inset:0;z-index:50;display:grid;place-items:center;padding:16px;background:#000a}
#nick{width:100%;font:inherit;font-size:18px;font-weight:500;color:#262520;background:#fff;border:2px solid #8f8a7c;border-radius:10px;min-height:50px;padding:0 14px;text-align:center}#ne{color:#a3220f;font-size:15px;min-height:23px;margin:6px 0 10px}
#game{display:grid;grid-template-columns:minmax(0,1fr);gap:12px;max-width:1120px;margin:auto;padding:10px 0 24px;justify-content:center}
.col{width:min(100%,calc(100vh - 150px));min-width:min(100%,320px);margin:auto}
.who{display:flex;align-items:center;gap:10px;padding:6px 12px;min-height:54px}
.who .av{width:40px;height:40px;border-radius:8px;background:var(--dk);padding:3px;flex:none}
.who .n{font-weight:700;line-height:1.2}
.cap{display:flex;flex-wrap:wrap;height:20px;overflow:hidden;font-size:13px;color:var(--dim);align-items:center}
.cap span{width:18px;height:18px;margin-right:-6px}.cap em{font-style:normal;margin-left:12px}
.who .t{margin-left:auto;font-size:14px;color:var(--dim);white-space:nowrap}
.who.on .t{background:var(--ink);color:#262520;padding:5px 12px;border-radius:8px;font-weight:500}
#board{position:relative;aspect-ratio:1;touch-action:none;user-select:none;-webkit-user-select:none;container-type:inline-size}
#board{box-shadow:0 0 0 6px #3f2d1c,0 0 0 8px #6b4d30,0 14px 30px 4px #0009;margin:8px}
#board::after{content:"";position:absolute;inset:0;pointer-events:none;background:radial-gradient(circle at 25% 10%,#fff3,transparent 55%),linear-gradient(160deg,transparent 60%,#0003)}
#pc{z-index:1}#ar{z-index:2}#pc .drag{filter:drop-shadow(0 10px 6px #0007)}
#gl{position:absolute;inset:0;width:100%;height:100%;display:none;z-index:3;cursor:grab}
#board.d3{box-shadow:none;margin:0 8px}#board.d3 #gl{display:block}#board.d3::after,#board.d3 #pc,#board.d3 #ar{display:none}#board.d3 #sq{opacity:0}
#view{grid-column:1/-1}
#fx{position:absolute;inset:0;pointer-events:none;z-index:8;overflow:hidden}#fx i{position:absolute;border-radius:2px}#fx div{position:absolute;width:12.5%;height:12.5%}
#sq .to::after{animation:pop .18s ease-out}@keyframes pop{from{transform:scale(0)}}
#sq .chk::before{animation:pulse .7s ease-in-out infinite alternate}@keyframes pulse{to{opacity:.35}}
#sq{display:grid;grid-template-columns:repeat(8,1fr);height:100%}
#sq button{position:relative;min-height:0;padding:0;border-radius:0;background:var(--c)}
#sq .l{--c:var(--lt);--t:#55753a}#sq .d{--c:var(--dk);--t:#f3f4dd}
#sq .last::before,#sq .sel::before{content:"";position:absolute;inset:0;background:var(--mark);opacity:.5}
#sq .hint::before{content:"";position:absolute;inset:0;background:#3fa9d8;opacity:.65}
#sq .chk::before{content:"";position:absolute;inset:0;background:#e23b2e;opacity:.75}
#sq .to::after{content:"";position:absolute;inset:34%;border-radius:50%;background:#0004}
#sq .to.full::after{inset:3%;background:none;border:1.1cqw solid #0004}
#sq :focus-visible{outline-offset:-4px;z-index:1}
#sq s{position:absolute;text-decoration:none;font-size:max(10px,2.500cqw);font-weight:700;color:var(--t);line-height:1}
#sq .f{right:5%;bottom:5%}#sq .r{left:5%;top:5%}
#pc{position:absolute;inset:0;pointer-events:none}
#pc div{position:absolute;width:12.5%;height:12.5%}
#pc .drag{z-index:5;scale:1.25}
.pop{position:absolute;inset:0;display:grid;place-items:center;background:#0007;z-index:9;padding:16px}
.card{animation:pop .25s cubic-bezier(.3,1.5,.6,1);background:var(--ink);color:#262520;border-radius:14px;padding:22px;text-align:center;width:min(100%,320px);box-shadow:0 10px 0 #0004}
.card h2{margin:0;font-size:28px;line-height:1.1;font-weight:800}.card p{margin:6px 0 16px}
.main{background:var(--go);color:#14200a;box-shadow:0 4px 0 var(--god);font-weight:700;border-radius:10px;width:100%;margin-bottom:12px}
.card .flat{background:none;text-decoration:underline;width:100%}
.pro{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}.pro button{background:var(--dk);border-radius:10px;padding:4px;aspect-ratio:1}
.side{background:var(--deep);display:flex;flex-direction:column;padding:14px;gap:12px;margin-inline:12px;border-radius:12px}
#stat{font-weight:700;font-size:18px;min-height:27px}
.btns{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.btns button{background:var(--up);border-radius:10px;font-weight:500;padding:0 6px}.btns button:disabled{opacity:.4;cursor:default}
.clock{display:flex;align-items:baseline;gap:10px;color:var(--dim)}.clock b{font-size:36px;line-height:1.1;font-weight:800;color:var(--ink);font-variant-numeric:tabular-nums}
.track{height:6px;border-radius:3px;background:var(--up);margin:8px 0 14px;overflow:hidden}#bar{height:100%;background:var(--go)}
#tally button{position:relative;display:flex;justify-content:space-between;align-items:center;gap:8px;width:100%;margin-bottom:6px;padding:0 12px;border-radius:8px;background:var(--up);overflow:hidden;text-align:left}
#tally button::before{content:"";position:absolute;inset:0 auto 0 0;width:var(--p);background:var(--god)}#tally button>*{position:relative}#tally b{font-size:18px}
#tally .my{box-shadow:inset 0 0 0 2px var(--mark)}#tally button:disabled{cursor:default}
#note{margin:8px 0 0;color:var(--dim);font-size:15px}.side .main{margin:0 0 4px}
#ar{position:absolute;inset:0;width:100%;height:100%;pointer-events:none}
#moves{overflow-y:auto;max-height:200px;margin:0;padding:0;list-style:none}
#moves li{display:grid;grid-template-columns:44px 1fr 1fr;padding:5px 8px;border-radius:6px}
#moves li:nth-child(odd){background:#ffffff0a}#moves li span:first-child{color:var(--dim)}
#moves .cur{font-weight:700;color:#b5df84}
.chat{background:var(--deep);margin-inline:12px;border-radius:12px;padding:14px;display:flex;flex-direction:column;gap:10px;height:480px}
.tabs{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:4px;background:#00000040;padding:4px;border-radius:12px}
.tabs button{background:none;border-radius:9px;font-weight:500;color:var(--dim);padding:0 4px}.tabs button[aria-pressed=true]{background:var(--up);color:var(--ink)}
.tabs #t-0[aria-pressed=true]{background:var(--lt);color:#262520}.tabs #t-1[aria-pressed=true]{background:#000;color:#fff}.tabs button:disabled{opacity:.45;cursor:default}
.tabs em{font-style:normal;font-size:13px;font-weight:700;background:#e2683c;color:#1d0d05;border-radius:9px;padding:1px 6px;margin-left:5px}
.two{grid-template-columns:1fr 1fr}
#hist{max-height:460px;overflow-y:auto;overscroll-behavior:contain}
#hist section{padding:0 0 14px}#hist section+section{border-top:1px solid var(--up);padding-top:12px}
#hist h3{margin:0 0 8px;font-size:16px;line-height:1.3;display:flex;align-items:center;gap:7px}#hist h3 i{width:24px;height:24px;flex:none}#hist h3 small{margin-left:auto;font-weight:400;font-size:14px;color:var(--dim)}
#hist .o{position:relative;display:grid;grid-template-columns:auto 1fr auto;gap:2px 10px;align-items:center;width:100%;min-height:44px;margin-bottom:5px;padding:6px 12px;border-radius:8px;background:var(--up);overflow:hidden;text-align:left}
#hist .o::before{content:"";position:absolute;inset:0 auto 0 0;width:var(--p);background:#55524a}#hist .o.win::before{background:var(--god)}#hist .o>*{position:relative}
#hist .o b{font-size:18px}#hist .o span{font-size:14px;color:#dcd7c9;line-height:1.3;overflow-wrap:anywhere}#hist .o.win span{color:#fff}
#hist p{margin:0;color:var(--dim);font-size:15px}#more{width:100%;background:var(--up);border-radius:10px}
.chat h2{margin:0;font-size:18px;line-height:1.3}.chat h2 small{display:block;font-weight:400;font-size:14px;color:var(--dim)}
#log{flex:1;overflow-y:auto;min-height:0;display:flex;flex-direction:column;gap:8px;overscroll-behavior:contain}
.m{background:var(--up);border-radius:4px 12px 12px;padding:7px 11px;max-width:92%;align-self:flex-start;overflow-wrap:anywhere}.m.me{align-self:flex-end;background:#45622c;border-radius:12px 4px 12px 12px}
.m header{display:flex;align-items:center;gap:6px;font-size:13px;color:#d5d0c2}.m header b{color:var(--ink)}.m header i{width:20px;height:20px;flex:none}.m header time{margin-left:auto;padding-left:8px}
.m p{margin:2px 0 0;font-size:15px;line-height:1.4}.m .go{display:block;margin-top:6px;background:var(--go);color:#14200a;font-weight:700;border-radius:8px;padding:0 12px}.m .go:disabled{background:#0004;color:var(--ink);cursor:default}
.m .x{background:none;min-height:28px;padding:0 4px;font-size:13px;color:#d5d0c2;text-decoration:underline}
#log>p{margin:auto;color:var(--dim);text-align:center;font-size:15px}
#say-f{display:flex;gap:8px}#say{flex:1;font:inherit;color:var(--ink);background:var(--up);border:0;border-radius:10px;padding:0 12px;min-height:44px}#say::placeholder{color:var(--dim)}
#say-f button{background:var(--go);color:#14200a;font-weight:700;border-radius:10px;padding:0 14px}#say-f button:disabled,#say:disabled{opacity:.5}
#renick{background:none;text-align:left;padding:0;min-height:32px;margin:-6px 0;font-size:14px;color:#b5df84;text-decoration:underline}
#push{background:var(--up);border-radius:10px;font-weight:500}#cn{margin:0;font-size:14px;color:#ffc27a}
@media(min-width:900px){#game{grid-template-columns:auto 330px;padding:16px;align-items:start}.col{width:min(calc(100vh - 170px),560px,calc(100vw - 390px));grid-row:1/3}.side,.chat{margin:0}.chat{height:440px}}
@media(min-width:1240px){#game{max-width:1400px;grid-template-columns:auto 320px 340px}.col{width:min(calc(100vh - 170px),680px,calc(100vw - 730px));grid-row:1}.chat{height:calc(100vh - 32px);max-height:800px}}
</style>
<main id="game" hidden>
<div class="col">
<div class="who" id="top"></div>
<div id="board"><div id="sq"></div><div id="pc"></div><svg id="ar" viewBox="0 0 8 8" aria-hidden="true"></svg><div id="fx" aria-hidden="true"></div><div id="pop" class="pop" hidden></div></div>
<div class="who" id="bot"></div>
</div>
<div class="side">
<div class="tabs two" id="st" role="group" aria-label="Раздел" hidden><button id="s-game">Game</button><button id="s-hist">Votes</button></div>
<div id="stat" role="status"></div>
<div id="vote" hidden><div class="clock"><b id="left"></b><span>until the move</span></div><div class="track"><div id="bar"></div></div><div id="tally"></div><p id="note"></p></div>
<div id="hist" hidden></div>
<ol id="moves" aria-label="Запись ходов"></ol>
<button class="main" id="fresh" hidden>Start a new game</button>
<div class="btns"><button id="undo">Undo</button><button id="hint">Hint</button><button id="flip">Flip board</button><button id="snd"></button><button id="res">Resign</button><button id="tochat" hidden>Chat</button><button id="menu">Teams</button><button id="view"></button></div>
</div>
<section class="chat" id="chat" hidden><span class="onl" hidden></span><div class="tabs" role="group" aria-label="Чаты"><button id="t-all">Everyone</button><button id="t-0">White</button><button id="t-1">Black</button></div><h2><span id="ct"></span><small id="cs"></small></h2><button id="renick" hidden></button>
<div id="log" role="log" aria-label="Сообщения"></div><p id="cn" role="status" hidden></p>
<button id="push" hidden></button>
<form id="say-f"><input id="say" maxlength="300" autocomplete="off" placeholder="Suggest a move to your team" aria-label="Сообщение"><button>Send</button></form></section>
</main>

<script id="eng">
// Правила и движок. Доска 0x88: 0 = a8, 0x77 = h8..h1. Белые 1-6 (П К С Л Ф Кр), чёрные 9-14.
const DIR={2:[-33,-31,-18,-14,14,18,31,33],3:[-17,-15,15,17],4:[-16,-1,1,16],5:[-17,-16,-15,-1,1,15,16,17],6:[-17,-16,-15,-1,1,15,16,17]};
const VAL=[0,100,320,330,500,900,0];
const T=s=>s.trim().split(/\s+/).map(Number);
const PST=[0,
T('0 0 0 0 0 0 0 0 50 50 50 50 50 50 50 50 10 10 20 30 30 20 10 10 5 5 10 25 25 10 5 5 0 0 0 20 20 0 0 0 5 -5 -10 0 0 -10 -5 5 5 10 10 -20 -20 10 10 5 0 0 0 0 0 0 0 0'),
T('-50 -40 -30 -30 -30 -30 -40 -50 -40 -20 0 0 0 0 -20 -40 -30 0 10 15 15 10 0 -30 -30 5 15 20 20 15 5 -30 -30 0 15 20 20 15 0 -30 -30 5 10 15 15 10 5 -30 -40 -20 0 5 5 0 -20 -40 -50 -40 -30 -30 -30 -30 -40 -50'),
T('-20 -10 -10 -10 -10 -10 -10 -20 -10 0 0 0 0 0 0 -10 -10 0 5 10 10 5 0 -10 -10 5 5 10 10 5 5 -10 -10 0 10 10 10 10 0 -10 -10 10 10 10 10 10 10 -10 -10 5 0 0 0 0 5 -10 -20 -10 -10 -10 -10 -10 -10 -20'),
T('0 0 0 0 0 0 0 0 5 10 10 10 10 10 10 5 -5 0 0 0 0 0 0 -5 -5 0 0 0 0 0 0 -5 -5 0 0 0 0 0 0 -5 -5 0 0 0 0 0 0 -5 -5 0 0 0 0 0 0 -5 0 0 0 5 5 0 0 0'),
T('-20 -10 -10 -5 -5 -10 -10 -20 -10 0 0 0 0 0 0 -10 -10 0 5 5 5 5 0 -10 -5 0 5 5 5 5 0 -5 0 0 5 5 5 5 0 -5 -10 5 5 5 5 5 0 -10 -10 0 5 0 0 0 0 -10 -20 -10 -10 -5 -5 -10 -10 -20'),
T('-30 -40 -40 -50 -50 -40 -40 -30 -30 -40 -40 -50 -50 -40 -40 -30 -30 -40 -40 -50 -50 -40 -40 -30 -30 -40 -40 -50 -50 -40 -40 -30 -20 -30 -30 -40 -40 -30 -30 -20 -10 -20 -20 -20 -20 -20 -20 -10 20 20 0 0 0 0 20 20 20 30 10 0 0 10 30 20'),
T('-50 -40 -30 -20 -20 -30 -40 -50 -30 -20 -10 0 0 -10 -20 -30 -30 -10 20 30 30 20 -10 -30 -30 -10 30 40 40 30 -10 -30 -30 -10 30 40 40 30 -10 -30 -30 -10 20 30 30 20 -10 -30 -30 -30 0 0 0 0 -30 -30 -50 -30 -30 -30 -30 -30 -30 -50')];
const RIGHTS=new Uint8Array(128).fill(15);RIGHTS[0x74]=12;RIGHTS[0x77]=14;RIGHTS[0x70]=13;RIGHTS[4]=3;RIGHTS[7]=11;RIGHTS[0]=7;
// Ход: from | to<<7 | превращение<<14 | флаг<<17 (1 = взятие на проходе, 2 = рокировка)
const FR=m=>m&127,TO=m=>m>>7&127,PR=m=>m>>14&7,FL=m=>m>>17;
function newPos(){const b=new Uint8Array(128),r=[4,2,3,5,6,3,2,4];for(let i=0;i<8;i++){b[i]=r[i]+8;b[16+i]=9;b[96+i]=1;b[112+i]=r[i]}return{b,t:0,c:15,e:-1,h:0,k:[0x74,4]}}
function attacked(S,q,by){const b=S.b,o=by*8,p=by?-16:16;
 for(const d of[p-1,p+1]){const x=q+d;if(!(x&0x88)&&b[x]===o+1)return true}
 for(const d of DIR[2]){const x=q+d;if(!(x&0x88)&&b[x]===o+2)return true}
 for(const d of DIR[6]){let x=q+d,n=0;const s=(d&1)&&d!==1&&d!==-1?3:4;while(!(x&0x88)){const c=b[x];if(c){if(c===o+s||c===o+5||(!n&&c===o+6))return true;break}x+=d;n=1}}
 return false}
const inCheck=(S,t=S.t)=>attacked(S,S.k[t],1-t);
function gen(S,caps){const b=S.b,t=S.t,out=[];
 for(let f=0;f<120;f++){if(f&0x88){f+=7;continue}const p=b[f];if(!p||p>>3!==t)continue;const k=p&7;
  if(k===1){const d=t?16:-16,last=t?7:0,x=f+d;
   const add=(to,fl)=>{if(to>>4===last)for(const r of[5,4,3,2])out.push(f|to<<7|r<<14);else out.push(f|to<<7|fl<<17)};
   if(!b[x]&&(!caps||x>>4===last)){add(x,0);if(!caps&&f>>4===(t?1:6)&&!b[x+d])add(x+d,0)}
   for(const y of[x-1,x+1])if(!(y&0x88)){if(b[y]){if(b[y]>>3!==t)add(y,0)}else if(y===S.e)add(y,1)}
  }else{for(const d of DIR[k]){let x=f+d;while(!(x&0x88)){const c=b[x];if(c){if(c>>3!==t)out.push(f|x<<7);break}if(!caps)out.push(f|x<<7);if(k===2||k===6)break;x+=d}}
   if(k===6&&!caps){const r=t?S.c>>2:S.c;if(r&3&&!inCheck(S)){
    if(r&1&&!b[f+1]&&!b[f+2]&&!attacked(S,f+1,1-t))out.push(f|(f+2)<<7|2<<17);
    if(r&2&&!b[f-1]&&!b[f-2]&&!b[f-3]&&!attacked(S,f-1,1-t))out.push(f|(f-2)<<7|2<<17)}}}}
 return out}
function make(S,m){const b=S.b,f=FR(m),to=TO(m),p=b[f],t=S.t,fl=FL(m),u=[b[to],S.c,S.e,S.h,p];
 b[to]=PR(m)?PR(m)+t*8:p;b[f]=0;
 if(fl===1)b[to+(t?-16:16)]=0;
 if(fl===2){const r=to>f;b[r?to-1:to+1]=4+t*8;b[r?to+1:to-2]=0}
 if((p&7)===6)S.k[t]=to;
 S.e=(p&7)===1&&Math.abs(to-f)===32?(f+to)/2:-1;
 S.h=(p&7)===1||u[0]?0:S.h+1;S.c&=RIGHTS[f]&RIGHTS[to];S.t=1-t;return u}
function unmake(S,m,u){const b=S.b,f=FR(m),to=TO(m),t=1-S.t,fl=FL(m);
 b[f]=u[4];b[to]=u[0];if(fl===1)b[to+(t?-16:16)]=9-t*8;
 if(fl===2){const r=to>f;b[r?to+1:to-2]=4+t*8;b[r?to-1:to+1]=0}
 if((u[4]&7)===6)S.k[t]=f;S.c=u[1];S.e=u[2];S.h=u[3];S.t=t}
function legal(S){return gen(S).filter(m=>{const u=make(S,m),ok=!inCheck(S,1-S.t);unmake(S,m,u);return ok})}
function key(S){let e=-1;if(S.e>=0)for(const m of legal(S))if(FL(m)===1)e=S.e;return S.b.join('')+'|'+S.b.reduce((a,p,i)=>p?a+i+'.'+p+',':a,'')+S.t+','+S.c+','+e}
function evalu(S){const b=S.b;let s=0,m=0;for(let i=0;i<120;i++){if(i&0x88){i+=7;continue}const p=b[i];if(!p)continue;const k=p&7,w=p<8;if(k>1&&k<6)m+=VAL[k];
  if(k<6){const q=w?i:i^0x70,v=VAL[k]+PST[k][(q>>4)*8+(q&7)];s+=w?v:-v}}
 const T6=PST[m<2700?7:6];for(const t of[0,1]){const q=t?S.k[1]^0x70:S.k[0],v=T6[(q>>4)*8+(q&7)];s+=t?-v:v}
 return S.t?-s:s}
let stopAt=0,nodes=0,killers=[];
function sorted(S,ms,first,ply){const b=S.b,k=killers[ply];return ms.map(m=>{const c=b[TO(m)];return[m,m===first?1e6:c?1e4+VAL[c&7]*10-VAL[b[FR(m)]&7]:PR(m)?9e3+PR(m):m===k?8e3:0]}).sort((x,y)=>y[1]-x[1])}
function quiet(S,a,b){if(!(++nodes&1023)&&Date.now()>stopAt)throw 0;const e=evalu(S);if(e>=b)return b;if(e>a)a=e;
 for(const[m]of sorted(S,gen(S,true),0,99)){const u=make(S,m);if(inCheck(S,1-S.t)){unmake(S,m,u);continue}
  let v;try{v=-quiet(S,-b,-a)}finally{unmake(S,m,u)}if(v>=b)return b;if(v>a)a=v}return a}
function search(S,d,a,b,ply){const ch=inCheck(S);if(ch&&ply<12)d++;if(d<=0)return quiet(S,a,b);
 if(!(++nodes&1023)&&Date.now()>stopAt)throw 0;if(S.h>=100)return 0;let any=false;
 for(const[m]of sorted(S,gen(S),0,ply)){const u=make(S,m);if(inCheck(S,1-S.t)){unmake(S,m,u);continue}any=true;
  let v;try{v=-search(S,d-1,-b,-a,ply+1)}finally{unmake(S,m,u)}
  if(v>=b){if(!S.b[TO(m)])killers[ply]=m;return b}if(v>a)a=v}
 return any?a:ch?ply-1e5:0}
function replay(ms){const S=newPos(),keys=[key(S)];for(const m of ms){make(S,m);keys.push(key(S))}return{S,keys}}
// Уровень: 0 лёгкий, 1 средний, 2 сложный
function think(ms,lv){const{S,keys}=replay(ms),L=[[1,400,130],[2,1500,25],[30,1500,4]][lv];let root=legal(S);if(!root.length)return 0;
 const noise=new Map(root.map(m=>[m,(Math.random()-.5)*L[2]]));stopAt=Date.now()+L[1];killers=[];let best=root[0];
 const rep=m=>{const u=make(S,m),k=key(S);unmake(S,m,u);return keys.filter(x=>x===k).length>=1};const reps=new Set(root.filter(rep));
 root=sorted(S,root,0,0).map(x=>x[0]);
 try{for(let d=1;d<=L[0];d++){let a=-1e6,cur=0;for(const m of root){const n=noise.get(m),u=make(S,m);let v;try{v=reps.has(m)?0:-search(S,d-1,-1e6,-(a-n),1)+n}finally{unmake(S,m,u)}if(v>a){a=v;cur=m}}
  best=cur;root=[best,...root.filter(m=>m!==best)];if(Math.abs(a)>9e4)break}}catch(e){if(e!==0)throw e}
 return best}
</script>
<script>
{
const $=i=>document.getElementById(i),MODES=[],TEAM=[],LET=[],NAME=[];
const load=(k,d)=>{try{return JSON.parse(localStorage.getItem(k))??d}catch{return d}},store=(k,v)=>{try{localStorage.setItem(k,JSON.stringify(v))}catch{}};
const svg=p=>`<svg class="p"><use href="#P${p&7}"/></svg>`,cl=p=>p>>3?'b':'w',nm=s=>'abcdefgh'[s&7]+(8-(s>>4));
// Язык: английский для всех, пока человек сам не выберет другой
let LG='en',langPick='';
const tr=(k,...a)=>{const s=TEXTS[LG][k]??TEXTS.en[k]??k;return a.length?s.replace(/\{(\d)\}/g,(m,i)=>a[i]??''):s};
const autoLang=()=>'en';
function setLang(c){langPick=Object.hasOwn(TEXTS,c)?c:'';LG=langPick||autoLang();document.documentElement.lang=LG;MODES.splice(0,9,tr('easy'),tr('medium'),tr('hard'),tr('two'));TEAM.splice(0,9,tr('white'),tr('black'));LET.splice(0,9,'','',...tr('letters').split(','));NAME.splice(0,9,'',...tr('pieces').split(','));
 for(const[q,k,at]of STATIC)document.querySelectorAll(q).forEach(e=>at?e.setAttribute(at,tr(k)):e.textContent=tr(k));
 $('lang').replaceChildren(...Object.entries(LANG_NAMES).sort((a,b)=>(b[0]==='en')-(a[0]==='en')).map(([v,t])=>new Option(t,v,false,v===LG)))}
const STATIC=[['#modes','rival','aria-label'],['#cont','cont'],['.team.w b','white'],['.team.b b','black'],['#nf h2','nickq'],['#nw','nickw'],['#nick','nickp','placeholder'],['#nno','cancel'],['#rl','rules'],['#rr','readrules'],['#agt','agree'],['#rt','rules'],['#pt','priv'],['#rc','close'],['#dm','delme'],['#s-game','game'],['#s-hist','voting'],['.clock span','tomove'],['#moves','moving','aria-label'],['#fresh','fresh'],['#undo','undo'],['#hint','hint'],['#flip','flip'],['#res','resign'],['#tochat','chat'],['#log','chat','aria-label'],['#say','say','aria-label'],['#say-f button','send'],['#lang','lang','aria-label']];
let V=false,train=false,G={side:0,mode:1,ms:[],over:null},pos=newPos(),keys=[],moves=[],san=[],sel=-1,hint=0,flip=0,busy=false,tok=0,playing=false,sound=load('chess-sound',true),score=load('chess-score',[0,0]),mode=load('chess-mode',1);

// Движок работает в отдельном потоке; если он недоступен, считаем здесь
let W=null,wait={};
try{W=new Worker(URL.createObjectURL(new Blob([$('eng').textContent+';onmessage=e=>postMessage([e.data[0],think(e.data[1],e.data[2])])'],{type:'text/javascript'})));
 W.onmessage=e=>{const f=wait[e.data[0]];delete wait[e.data[0]];f?.f(e.data[1])};
 W.onerror=()=>{W=null;const w=wait;wait={};for(const i in w)w[i].f(think(w[i].ms,w[i].lv))}}catch{W=null}
let n=0;const ask=(ms,lv)=>new Promise(f=>{if(W){wait[++n]={f,ms,lv};W.postMessage([n,ms,lv])}else setTimeout(()=>f(think(ms,lv)),60)});

let ac;const beep=(hz,t=.07)=>{if(!sound)return;try{ac??=new AudioContext();if(ac.state==='suspended')ac.resume();const o=ac.createOscillator(),g=ac.createGain();o.type='triangle';o.frequency.setValueAtTime(hz,ac.currentTime);o.frequency.exponentialRampToValueAtTime(hz/2,ac.currentTime+t);g.gain.setValueAtTime(.25,ac.currentTime);g.gain.exponentialRampToValueAtTime(.001,ac.currentTime+t);o.connect(g).connect(ac.destination);o.start();o.stop(ac.currentTime+t)}catch{}};

const calm=matchMedia('(prefers-reduced-motion:reduce)'),an=(e,k,o)=>calm.matches?null:e?.animate(k,o),fx=(e,k,o)=>{if(calm.matches)return;$('fx').append(e);e.animate(k,o).onfinish=()=>e.remove()};
const cell=s=>[(flip?7-(s&7):s&7)*12.5,(flip?7-(s>>4):s>>4)*12.5];
function boom(s,p){if(d3)return;const[x,y]=cell(s),e=document.createElement('div');e.className=cl(p);e.style.cssText=`left:${x}%;top:${y}%`;e.innerHTML=svg(p);fx(e,[{opacity:1,transform:'none'},{opacity:1,transform:'none',offset:.4},{opacity:0,transform:'translateY(-60%) rotate(50deg) scale(.4)'}],{duration:620,easing:'ease-in'});
 for(let i=0;i<12;i++){const d=document.createElement('i'),a=i/12*6.28,r=50+Math.random()*50;d.style.cssText=`left:${x+5.5}%;top:${y+5.5}%;width:1.6%;height:1.6%;background:${p>>3?'#5a554e':'#fff6dc'}`;fx(d,[{opacity:0,transform:'none',offset:0},{opacity:1,transform:'none',offset:.35},{opacity:0,transform:`translate(${Math.cos(a)*r}px,${Math.sin(a)*r}px) rotate(200deg)`}],{duration:750,easing:'ease-out',fill:'backwards'})}}
function confetti(){for(let i=0;i<70;i++){const d=document.createElement('i');d.style.cssText=`left:${Math.random()*100}%;top:-4%;width:2%;height:3%;background:${['#f4e04d','#79ad45','#fff6dc','#e2683c','#3fa9d8'][i%5]}`;fx(d,[{transform:'none'},{transform:`translate(${Math.random()*120-60}px,${$('board').clientHeight*1.12}px) rotate(${Math.random()*1400}deg)`}],{duration:1600+Math.random()*1800,delay:Math.random()*700,easing:'cubic-bezier(.3,.2,.7,1)',fill:'backwards'})}}
const intro=()=>$('pc').querySelectorAll('div').forEach((e,i)=>an(e,[{opacity:0,transform:'translateY(-120%)'},{opacity:1,transform:'none'}],{duration:380,delay:i*14,easing:'cubic-bezier(.3,1.4,.6,1)',fill:'backwards'}));
// 3D-доска: если библиотека или WebGL недоступны, остаётся обычная
let g3=null,d3=false,focus3=-1,is3=load('chess-view3',false),load3d=false,arrows3=[],over3='';
function setView(v){d3=v&&!!g3;$('board').classList.toggle('d3',d3);g3?.show(d3);if(d3)g3.turn(flip,true)}
function load3(){if(g3||load3d)return;load3d=true;const no=()=>{load3d=false;is3=false;g3=null;d3=false;view3='v3fail';if(playing)draw()};const s=document.createElement('script');s.integrity='sha384-CI3ELBVUz9XQO+97x6nwMDPosPR5XvsxW2ua7N1Xeygeh1IxtgqtCkGfQY9WWdHu';s.crossOrigin='anonymous';s.src='https://cdn.jsdelivr.net/npm/three@0.128.0/build/three.min.js';s.onload=()=>{try{g3=Board3D($('board'),()=>calm.matches);g3.canvas.addEventListener('webglcontextlost',e=>{e.preventDefault();setView(false);no()});view3='';load3d=false;setView(is3);if(playing)draw()}catch{no();return}load3d=false};s.onerror=no;document.head.append(s)}
let view3='';
function draw3(anim,lm,chk,tos){if(!d3)return;g3.sync(pos.b,anim);const secret=V&&team>=0&&game&&team!==game.pos.t;
 g3.paint({sel,chk,focus:focus3,last:lm?[FR(lm),TO(lm)]:[],hint:hint?[FR(hint),TO(hint)]:[],to:[...tos].map(([s,m])=>[s,!!pos.b[s]||FL(m)===1]),arrows:!V||secret||G.over?[]:arrows3});
 if(anim&&chk>=0)g3.check(chk);const k=G.over&&G.over.w>=0?(G.gid||'')+G.ms.length+'.'+G.over.w:'';if(k&&k!==over3)g3.finale(G.over.w);over3=k}
let lastPc='',lastArr='',lastBar={};
function toSan(S,m,all){const p=S.b[FR(m)]&7,to=TO(m),f=FR(m),x=S.b[to]||FL(m)===1;let s;
 if(FL(m)===2)s=to>f?'O-O':'O-O-O';
 else if(p===1)s=(x?nm(f)[0]+'x':'')+nm(to)+(PR(m)?'='+LET[PR(m)]:'');
 else{const o=all.filter(q=>q!==m&&TO(q)===to&&(S.b[FR(q)]&7)===p);let d='';if(o.length)d=!o.some(q=>(FR(q)&7)===(f&7))?nm(f)[0]:!o.some(q=>FR(q)>>4===f>>4)?nm(f)[1]:nm(f);s=LET[p]+d+(x?'x':'')+nm(to)}
 const u=make(S,m);if(inCheck(S))s+=legal(S).length?'+':'#';unmake(S,m,u);return s}
function rebuild(){pos=newPos();keys=[key(pos)];san=[];for(const m of G.ms){san.push(toSan(pos,m,legal(pos)));make(pos,m);keys.push(key(pos))}moves=legal(pos)}
function verdict(){if(!moves.length)return inCheck(pos)?{w:1-pos.t,why:'mate'}:{w:-1,why:'stale'};
 if(pos.h>=100)return{w:-1,why:'fifty'};if(keys.filter(k=>k===keys.at(-1)).length>=3)return{w:-1,why:'three'};
 const r=[...pos.b].filter(p=>p&&(p&7)!==6);if(!r.length||(r.length===1&&[2,3].includes(r[0]&7)))return{w:-1,why:'insuff'};return null}
const save=()=>{if(!V)store('chess-game',G)},bot=()=>G.mode<3,mine=()=>!G.over&&!busy&&(V?canVote():!bot()||pos.t===G.side);

function draw(anim){
 const q=$('sq'),lm=G.ms.at(-1),chk=inCheck(pos)?pos.k[pos.t]:-1,tos=new Map(moves.filter(m=>FR(m)===sel).map(m=>[TO(m),m]));let h='',pc='';
 for(let i=0;i<64;i++){const j=flip?63-i:i,s=(j>>3)*16+(j&7),p=pos.b[s],c=[(j>>3)+(j&7)&1?'d':'l'];
  if(lm&&(s===FR(lm)||s===TO(lm)))c.push('last');if(s===sel)c.push('sel');if(hint&&(s===FR(hint)||s===TO(hint)))c.push('hint');if(s===chk)c.push('chk');if(tos.has(s))c.push('to',p||FL(tos.get(s))===1?'full':'free');
  h+=`<button data-s="${s}" class="${c.join(' ')}" aria-label="${nm(s)}${p?', '+TEAM[p>>3]+' '+NAME[p&7]:''}">${i%8?'':`<s class="r">${nm(s)[1]}</s>`}${i>55?`<s class="f">${nm(s)[0]}</s>`:''}</button>`;
  if(p)pc+=`<div class="${cl(p)}" data-p="${s}" style="left:${i%8*12.5}%;top:${(i>>3)*12.5}%">${svg(p)}</div>`}
 const foc=q.contains(document.activeElement)&&document.activeElement.dataset.s;q.innerHTML=h;if(pc!==lastPc)$('pc').innerHTML=lastPc=pc;if(foc)q.querySelector(`[data-s="${foc}"]`).focus({preventScroll:true});
 if(anim&&lm){const go=(f,t)=>{const e=$('pc').querySelector(`[data-p="${t}"]`),z=flip?-1:1,x=((f&7)-(t&7))*100*z,y=((f>>4)-(t>>4))*100*z;if(!e)return;e.style.zIndex=4;an(e,[{transform:`translate(${x}%,${y}%)`},{transform:`translate(${x/2}%,${y/2-14}%) scale(1.22)`},{transform:'translate(0,0) scale(1)',offset:.85},{transform:'scale(1.08,.92)',offset:.93},{transform:'none'}],{duration:380,easing:'ease-in-out'})};
  const f=FR(lm),t=TO(lm);go(f,t);if(FL(lm)===2)t>f?go(t+1,t-1):go(t-2,t+1)}
 if(anim&&lm){const o=replay(G.ms.slice(0,-1)).S,t=TO(lm),q=FL(lm)===1?t+(o.t?-16:16):t;if(o.b[q])boom(q,o.b[q]);if(chk>=0)an($('pc').querySelector(`[data-p="${chk}"]`),[0,-7,7,-5,5,0].map(x=>({transform:`translateX(${x}%)`})),{duration:420,delay:360})}
 if(V&&game&&!game.over){const c=count(game,votes),my=want?.m||myVote();arrows3=c.slice(0,3).map(x=>[FR(x.m),TO(x.m),.1+.16*x.n/c[0].n,x.m===my?'#ff9d1c':'#1f8fd6'])}
 draw3(anim,lm,chk,tos);$('view').disabled=load3d;$('view').textContent=load3d?tr('v3load'):d3?tr('v2'):tr(view3||'v3');
 // Съеденные фигуры и перевес
 const cnt=[0,0].map(()=>Array(7).fill(0));for(const p of pos.b)if(p)cnt[p>>3][p&7]++;
 const full=[0,8,2,2,2,1],pts=[0,1,3,3,5,9],mat=t=>pts.reduce((a,v,k)=>a+v*cnt[t][k],0);
 const row=(el,t)=>{let c='';for(let k=1;k<6;k++)for(let i=cnt[1-t][k];i<full[k];i++)c+=`<span class="${t?'w':'b'}">${svg(k)}</span>`;const d=mat(t)-mat(1-t),on=!G.over&&pos.t===t;
  el.className='who'+(on?' on':'');el.innerHTML=`<div class="av ${t?'b':'w'}">${svg(6)}</div><div><div class="n">${!V&&bot()?(t===G.side?tr('you'):tr('comp')+', '+MODES[G.mode].toLowerCase()):TEAM[t]}</div><div class="cap">${c}${d>0?`<em>+${d}</em>`:''}</div></div><div class="t">${V?(on?tr('votingNow'):team===t?tr('yourteam'):''):on?(bot()&&t!==G.side?tr('thinking'):tr('moving')):TEAM[t]}</div>`};
 row($('top'),flip?0:1);row($('bot'),flip?1:0);
 let l='';for(let i=0;i<san.length;i+=2)l+=`<li><span>${i/2+1}.</span><span class="${i===san.length-1?'cur':''}">${san[i]}</span><span class="cur">${san[i+1]?(i+1===san.length-1?san[i+1]:`<span style="color:var(--ink);font-weight:400">${san[i+1]}</span>`):''}</span></li>`;
 $('moves').innerHTML=l||'<li style="display:block;color:var(--dim)">'+tr('nomoves')+'</li>';$('moves').scrollTop=1e6;
 $('stat').textContent=G.over?(G.over.w<0?tr('draw')+'. ':tr('won',TEAM[G.over.w])+' ')+why(G.over):(chk>=0?tr('check')+' ':'')+(bot()?(pos.t===G.side?tr('yourmove'):tr('comp')+': '+tr('thinking').toLowerCase()):tr('turn',TEAM[pos.t]));
 for(const i of['undo','hint','res'])$(i).hidden=V;$('tochat').hidden=!V;$('menu').textContent=V?tr('home'):tr('teams');$('vote').hidden=!V||!!G.over;$('ar').innerHTML='';if(!V)$('chat').hidden=true;drawSide();if(V){drawVote();drawChat();$('snd').textContent=sound?tr('sndon'):tr('sndoff');return}$('fresh').hidden=true;
 $('undo').disabled=busy||!!G.over||G.ms.length<(bot()&&G.side===1?2:1);$('hint').disabled=!mine();$('res').disabled=!!G.over;$('snd').textContent=sound?tr('sndon'):tr('sndoff')}

function finish(v){G.over=v;if(v.w>=0){score[v.w]++;store('chess-score',score)}save();draw();beep(v.w<0?300:660,.35);if(v.w>=0&&(!bot()||v.w===G.side))confetti();showEnd()}
const why=v=>v.why==='resigned'?tr('resigned',TEAM[1-v.w]):tr(v.why);
function showEnd(){const v=G.over,me=bot()&&v.w>=0;$('pop').innerHTML=`<div class="card"><h2>${v.w<0?tr('draw'):me?(v.w===G.side?tr('youwon'):tr('compwon')):tr('won',TEAM[v.w])}</h2><p>${why(v)}. ${tr('score',score[0],score[1])}</p><button class="main" id="again">${tr('again')}</button><button class="flat" id="look">${tr('look')}</button></div>`;$('pop').hidden=false;
 $('again').onclick=()=>begin(G.side,G.mode);$('look').onclick=()=>$('pop').hidden=true}
function play(m,anim=true){if(V){castVote(m);return}const cap=pos.b[TO(m)]||FL(m)===1;san.push(toSan(pos,m,moves));make(pos,m);G.ms.push(m);keys.push(key(pos));moves=legal(pos);sel=-1;hint=0;save();draw(anim);beep(inCheck(pos)?620:cap?240:400);const v=verdict();if(v)finish(v);else reply()}
async function reply(){if(!bot()||G.over||pos.t===G.side)return;const t=++tok;busy=true;draw.call(0,false);const[m]=await Promise.all([ask(G.ms,G.mode),new Promise(r=>setTimeout(r,450))]);if(t!==tok)return;busy=false;if(m)play(m)}
function attempt(to,anim){const c=moves.filter(m=>FR(m)===sel&&TO(m)===to);if(!c.length)return false;if(c.length===1){play(c[0],anim);return true}
 $('pop').innerHTML=`<div class="card"><h2 style="margin-bottom:14px">${tr('promo')}</h2><div class="pro ${pos.t?'b':'w'}">${c.map(m=>`<button data-m="${m}" aria-label="${NAME[PR(m)]}">${svg(PR(m))}</button>`).join('')}</div></div>`;$('pop').hidden=false;
 $('pop').onclick=e=>{const b=e.target.closest('[data-m]');$('pop').hidden=true;$('pop').onclick=null;if(b)play(+b.dataset.m,false);else{sel=-1;draw()}};return true}
function show(g){playing=g;$('start').hidden=g;$('game').hidden=!g;if(!g)drawStart();scrollTo(0,0)}
function drawStart(){
 $('h1').textContent=train?tr('training'):tr('h1');$('lead').textContent=train?tr('lead2'):tr('lead');
 $('train').textContent=train?tr('back'):tr('train');$('modes').hidden=!train;$('live').hidden=train;
 $('cont').hidden=!train||!(G.ms.length&&!G.over);
 $('modes').innerHTML=MODES.map((m,i)=>`<button data-m="${i}" aria-pressed="${i===mode}">${m}</button>`).join('');
 const mem=members(),sc=train?score:game?.score||[0,0];
 document.querySelectorAll('.team').forEach(b=>{const t=+b.dataset.side,lock=!train&&team>=0;$(t?'sb':'sw').innerHTML=(train?(t?tr('second'):tr('first')):tr('players',mem[t]))+'<br>'+tr('wins',sc[t]);
  b.disabled=!train&&(!net.ready||lock&&team!==t&&(left()<1||!net.write||!!game.over));b.querySelector('i').textContent=train?tr('play'):lock?(team===t?tr('togame'):game.over?tr('over'):left()<1?tr('noswap'):sure3===t?tr('sure'):tr('switch')):net.write?tr('join'):tr('watch')});
 $('swaps').hidden=train||team<0;$('swaps').textContent=tr('swaps',TEAM[team],left(),SWAPS);
 if(!train)$('live').textContent=net.err?tr(net.err):(!net.ready?tr('connecting'):!game?tr('notstarted'):game.over?tr('over'):tr('live',TEAM[game.pos.t],clock()))}

// ---- Партия команд: общая доска games/current, голос каждого в votes/<id> ----
const DAY=864e5,SWAPS=5;let sure3=-1,sure3t=0;const mineRow=()=>votes.find(v=>v.id===uid&&game&&v.g===game.id),used=()=>Math.max(0,mineRow()?.sw|0),left=()=>Math.max(0,SWAPS-used());
let net={ready:false,write:false,owner:false,err:''},db=null,uid=null,game=null,votes=[],team=-1,skew=0,saving=false,want=null,working=false,retry=0,msg='';
const now=()=>Date.now()+skew,members=()=>{const c=[0,0];for(const v of votes)if(game&&v.g===game.id&&(v.team===0||v.team===1))c[v.team]++;return c};
const clock=()=>{const s=Math.max(0,Math.ceil((game.end-now())/1000)),z=x=>String(x).padStart(2,'0');return z(Math.floor(s/3600))+':'+z(Math.floor(s/60)%60)+':'+z(s%60)};
const canVote=()=>!!game&&!game.over&&net.write&&!tampered&&!banned.has(uid)&&team===game.pos.t&&game.end>now()&&!working;
function parseGame(d){if(!d||typeof d.id!=='string'||d.id.length>40||!Array.isArray(d.ms)||d.ms.length>1200||!good({ms:d.ms}))return null;const{S,keys}=replay(d.ms);const sp=[pos,keysOf(),moves];pos=S;setKeys(keys);moves=legal(S);const over=verdict();[pos,moves]=[sp[0],sp[2]];setKeys(sp[1]);
 return{id:d.id,ms:[...d.ms],end:Number(d.end)||0,prev:d.prev&&typeof d.prev.id==='string'&&Array.isArray(d.prev.ms)?{id:d.prev.id,ms:[...d.prev.ms]}:null,score:[d.score?.[0]|0,d.score?.[1]|0],pos:S,legal:legal(S),over,hist:Array.isArray(d.hist)?d.hist.slice(0,d.ms.length).map(l=>{try{const a=JSON.parse(l);return Array.isArray(a)?a.filter(Array.isArray):[]}catch{return[]}}):[],last:d.last?{n:d.last.n|0,all:d.last.all|0}:null}}
const keysOf=()=>keys,setKeys=k=>{keys=k};
// Подсчёт: больше голосов; при равенстве ход, за который проголосовали раньше
function count(g,vs){const m=new Map();for(const v of vs)if(!banned.has(v.id)&&v.g===g.id&&v.ply===g.ms.length&&v.team===g.pos.t&&g.legal.includes(v.m)){const x=m.get(v.m)||{m:v.m,n:0,at:Infinity,by:''};x.n++;const w=Math.max(Number(v.at)||Infinity,g.end-DAY);if(w<x.at||!x.by){x.at=w;x.by=String(v.id||'')}m.set(v.m,x)}return[...m.values()].sort((a,b)=>b.n-a.n||(a.at<b.at?-1:a.at>b.at?1:a.m-b.m))}
const myVote=()=>{const v=votes.find(v=>v.id===uid);return v&&game&&v.g===game.id&&v.ply===game.ms.length&&game.legal.includes(v.m)?v.m:0};
const plural=n=>tr('votes',n);

function drawVote(){if(!game)return;const c=count(game,votes),all=c.reduce((s,x)=>s+x.n,0),my=want?.m||myVote(),t=game.pos.t,secret=team>=0&&team!==t;
 $('fresh').hidden=!(game.over&&net.write);
 if(game.over)return;
 $('stat').textContent=(inCheck(game.pos)?tr('check')+' ':'')+(team===t?(my?tr('yourvote',toSan(game.pos,my,game.legal)):tr('pick')):tr('votingNow')+': '+TEAM[t]);
 $('tally').innerHTML=secret?'':c.slice(0,6).map(x=>`<button data-m="${x.m}" class="${x.m===my?'my':''}" style="--p:${x.n/all*100}%" ${canVote()?'':'disabled'}><b>${toSan(game.pos,x.m,game.legal)}</b><span>${plural(x.n)}, ${Math.round(x.n/all*100)}%</span></button>`).join('');
 $('note').textContent=msg||(secret?tr('secret',all):!all?tr('novotes'):team===t?tr('canchange'):'')+(!msg&&game.last?' '+tr('lastmove',game.last.n,game.last.all):'');
 $('tally').querySelectorAll('button').forEach(e=>{const p=parseFloat(e.style.getPropertyValue('--p')),o=lastBar[e.dataset.m];if(o!==p&&!calm.matches)e.animate([{'--p':(o||0)+'%'},{'--p':p+'%'}],{duration:500,easing:'ease-out'})});lastBar=Object.fromEntries(c.map(x=>[x.m,x.n/all*100]));
 if(!secret){const xy=s=>[(flip?7-(s&7):s&7)+.5,(flip?7-(s>>4):s>>4)+.5];$('ar').innerHTML=c.slice(0,3).reverse().map(x=>{const[a,b]=xy(FR(x.m)),[u,v]=xy(TO(x.m)),L=Math.hypot(u-a,v-b),dx=(u-a)/L,dy=(v-b)/L,w=.07+.1*x.n/c[0].n,q=w*2.2,e=[u-dx*q*1.6,v-dy*q*1.6];
  return`<g fill="${x.m===my?'#f0a020':'#2f8fc4'}" stroke="${x.m===my?'#f0a020':'#2f8fc4'}" opacity=".8"><path d="M${a} ${b}L${e}" stroke-width="${w}"/><path stroke="none" d="M${u} ${v}L${e[0]-dy*q} ${e[1]+dx*q}L${e[0]+dy*q} ${e[1]-dx*q}z"/></g>`}).join('');const k=G.ms.length+c.slice(0,3).map(x=>x.m).join();if(k!==lastArr){lastArr=k;an($('ar'),[{opacity:0},{opacity:1}],{duration:350})}}
 drawPush();tick()}
// Вкладка «Голосование»: что предлагали в каждом раунде, новые сверху
let side='game',shown=20;
function drawSide(){$('st').hidden=!V;const hs=V&&side==='hist';$('s-game').setAttribute('aria-pressed',!hs);$('s-hist').setAttribute('aria-pressed',hs);$('hist').hidden=!hs;$('moves').hidden=hs;$('tally').hidden=$('note').hidden=hs;if(!hs||!game)return;
 const el=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e},out=[],n=game.ms.length;
 const block=(ply,list,win,live)=>{const t=ply%2,s=el('section'),hd=el('h3'),ic=el('i',t?'b':'w'),all=list.reduce((a,x)=>a+x.n,0);ic.innerHTML=svg(1);hd.append(ic,live?tr('now',TEAM[t]):tr('moven',ply/2+1|0,TEAM[t]),el('small','',all?plural(all):''));s.append(hd);
  if(live&&team>=0&&team!==t){s.append(el('p','',tr('oppo')));return s}
  if(!list.length){s.append(el('p','',live?tr('nobody'):tr('nosaved',san[ply])));return s}
  for(const x of list){const can=live&&canVote(),o=el(can?'button':'div','o'+(x.m===win?' win':''));o.style.setProperty('--p',x.n/all*100+'%');const by=nickOf(x.by);
   o.append(el('b','',sanAt(game.id,ply,x.m)),el('span','',[x.m===win?tr('played'):live&&x.m===myVote()?tr('you'):'',by?tr('firstvote',by):''].filter(Boolean).join('. ')),el('strong','',String(x.n)));if(can)o.onclick=()=>castVote(x.m);s.append(o)}
  return s};
 if(!game.over)out.push(block(n,count(game,votes),0,true));
 for(let i=n-1;i>=Math.max(0,n-shown);i--)out.push(block(i,(game.hist[i]||[]).map(a=>({m:a[0],n:Math.max(0,a[1]|0),by:String(a[2]||'')})).filter(x=>x.n&&sanAt(game.id,i,x.m)),game.ms[i],false));
 if(n>shown){const b=el('button','',tr('older'));b.id='more';b.onclick=()=>{shown+=20;drawSide()};out.push(b)}
 const top=$('hist').scrollTop;$('hist').replaceChildren(...out);$('hist').scrollTop=top}
function tick(){if(!game||game.over)return;if(!playing){if(!train&&net.ready&&!net.err)drawStart.live();return}if(!V)return;$('left').textContent=clock();$('bar').style.width=Math.max(0,Math.min(100,(game.end-now())/DAY*100))+'%'}
drawStart.live=()=>{$('live').textContent=tr('live',TEAM[game.pos.t],clock())};
setInterval(()=>{tick();if(game&&!game.over&&net.write&&game.end<=now()&&Date.now()>retry)resolveRound()},1000);

function enterVote(){V=true;tok++;busy=false;sel=-1;hint=0;flip=team===1?1:0;$('pop').hidden=true;$('pop').onclick=null;syncBoard(false);show(true);if(d3){g3.forget();g3.turn(flip,true)}draw();if(game.over?.w>=0)confetti();else intro()}
function syncBoard(anim){const add=V&&game.ms.length===G.ms.length+1&&anim;G={side:Math.max(team,0),mode:4,ms:game.ms,over:game.over};sel=-1;rebuild();return add}
function refresh(){const v=votes.find(v=>v.id===uid);team=game&&v?.g===game.id&&(v.team===0||v.team===1)?v.team:-1;if(!playing){drawStart();return}if(!V)return;if(!game){leave();return}
 if(G.ms.length!==game.ms.length||G.gid!==game.id){if(G.gid&&G.gid!==game.id){leave();return}const a=syncBoard(true);G.gid=game.id;$('pop').hidden=true;draw(a);if(a){beep(400);if(game.over?.w>=0)confetti()}}else if(!dr)draw()}
function leave(){V=false;tok++;busy=false;$('pop').hidden=true;const g=load('chess-game',null);G=good(g)?g:{side:0,mode:1,ms:[],over:null};show(false)}
const fail=e=>{msg=e?.code==='invalid_argument'?tr('viewonly'):tr('savefail');if(e?.code==='invalid_argument')net.write=false;if(playing)draw();else{$('live').textContent=msg}};

// Защита партии. safe/current может записать только владелец: это последняя проверенная позиция.
// Любая чужая правка сверяется с ней: ходы можно только дописывать, не чаще одного в 24 часа.
const SLACK=72e5;let rawGame,safe,tampered=false,safeBusy=false;
const starts=(a,b)=>a.length<=b.length&&a.every((m,i)=>m===b[i]);
function fair(g,s){if(!s)return true;if(!g||g.end>now()+DAY+SLACK)return false;
 if(g.id!==s.id){const p=g.prev;if(s.over)return true;if(!p||p.id!==s.id||!starts(s.ms,p.ms)||!good({ms:p.ms}))return false;const f=parseGame({id:'x',ms:p.ms});return!!f?.over}
 if(!starts(s.ms,g.ms))return false;const add=g.ms.length-s.ms.length,late=now()+SLACK-s.end;if(add>(late<0?0:Math.floor(late/DAY)+1))return false;if(!add&&g.end<s.end)return false;
 const sum=g.score[0]+g.score[1]-s.score[0]-s.score[1];return sum===(!s.over&&g.over&&g.over.w>=0?1:0)&&g.score[0]>=s.score[0]&&g.score[1]>=s.score[1]}
const packGame=g=>({id:g.id,ms:g.ms,end:g.end,score:g.score,last:g.last,hist:g.hist.map(l=>JSON.stringify(l)),prev:g.prev});
function judge(){if(rawGame===undefined||safe===undefined)return false;const g=rawGame?parseGame(rawGame):null;tampered=!fair(g,safe);game=tampered?safe:g;
 $('guard').hidden=!tampered;$('gt').textContent=tr('tamper');$('g1').hidden=$('g2').hidden=!net.owner;$('g1').textContent=tr('restore');$('g2').textContent=tr('keepit');
 if(net.owner&&!tampered&&g&&(!safe||safe.id!==g.id||safe.ms.length!==g.ms.length||safe.end!==g.end))saveSafe(g);return true}
async function saveSafe(g){if(safeBusy)return;safeBusy=true;try{await db.doc('safe/current').set(packGame(g))}catch{}safeBusy=false}
async function guardFix(back){if(!net.owner||!safe)return;try{if(back){await db.doc('games/current').set(packGame(safe));rawGame=packGame(safe)}else{const g=parseGame(rawGame);if(!g){await guardFix(true);return}await db.doc('safe/current').set(packGame(g));safe=g}judge();refresh()}catch(e){fail(e)}}
async function castVote(m){want={g:game.id,team,ply:game.ms.length,m,at:Math.round(now()),sw:used()};sel=-1;msg='';draw();beep(500);if(saving)return;saving=true;
 while(want){const w=want;try{await db.doc('votes/'+uid).set(w);votes=[...votes.filter(v=>v.id!==uid),{...w,id:uid}]}catch(e){want=null;saving=false;fail(e);return}if(want===w)want=null}saving=false;refresh()}
// Общую запись меняет один участник: короткая блокировка, свежее чтение, запись. Время берём у сервера.
async function locked(fn){if(working||tampered)return;working=true;try{const ref=db.doc('games/current'),l=await ref.acquire({holder:uid+'-'+Math.random().toString(36).slice(2),ttlMs:15000});if(!l.acquired)return;if(l.expiresAt)skew=Date.parse(l.expiresAt)-15000-Date.now();
  const s=await ref.get();if(s.metadata?.fromCache||!fair(s.exists?parseGame(s.data()):null,safe)&&(s.exists||safe))return;const next=await fn(parseGame(s.data()),s.data());if(next){await ref.set(next);rawGame=next;game=parseGame(next)}}finally{working=false}}
async function resolveRound(){retry=Date.now()+20000+Math.random()*5000;try{await locked(async g=>{if(!g||g.over||g.id!==game.id||g.ms.length!==game.ms.length||g.end>now())return;
  const q=await db.collection('votes').where('g','==',g.id).limit(1000).get();if(q.metadata?.fromCache)return;const c=count(g,q.docs.map(d=>({...d.data(),id:d.id}))),end=Math.round(now()+DAY);
  const o={prev:g.prev,id:g.id,ms:g.ms,end,score:g.score,last:g.last,hist:g.hist.map(l=>JSON.stringify(l))};if(c.length){while(o.hist.length<g.ms.length)o.hist.push('[]');o.hist.push(JSON.stringify(c.slice(0,15).map(x=>[x.m,x.n,x.by])));o.ms=[...g.ms,c[0].m];o.last={n:c[0].n,all:c.reduce((s,x)=>s+x.n,0)};const f=parseGame(o);if(f.over&&f.over.w>=0){o.score=[...g.score];o.score[f.over.w]++}}return o})}catch(e){if(e?.code==='invalid_argument')fail(e)}refresh()}
const freshGame=(score,prev=null)=>({prev,id:Math.random().toString(36).slice(2,12),ms:[],end:Math.round(now()+DAY),score,last:null,hist:[]});
// Правила: согласие хранится в chat/<id>.ok как номер версии. mod/state ведёт только владелец сайта.
const RULES=1,okOf=id=>rows?.find(r=>r.id===id)?.ok|0;let banned=new Set(),reps=[],myRep=[],repBusy=false;
const W0='(?<!\\p{L})',BAD=new RegExp(['пизд',W0+'(?:на|по|ни|о|до)?ху[йёяеи]',W0+'(?:за|вы|у|на|съ|разъ|по|до|отъ)?[её]б(?:а|у|л|н|ы)','бляд','блят',W0+'бля(?!\\p{L})',W0+'сук[аиу](?!\\p{L})','пид[оа]р','гандон',W0+'муда[кч]','қотақ',W0+'сігей','fuck',W0+'shit','bitch','cunt(?!h)','nigg(?:a|er)','faggot','whore'].join('|'),'iu');
const LINK=/https?:|www\.|t\.me\/|[\w.+-]+@[\w-]+\.\w+|[\p{L}\d-]+\.(?:com|ru|kz|net|org|io|me|gg|xyz|info|ua|by|uz|link|site|online|shop|рф|қаз)(?![\p{L}\d])|(?:\+?\d[\s().-]*){9,}/iu;
const breaks=t=>LINK.test(t)?'nolinks':BAD.test(t)?'nobad':'';
function openRules(){$('rb').replaceChildren(...[1,2,3,4,5,6,7,8].map(i=>{const e=document.createElement('li');e.textContent=tr('r'+i);return e}));$('pb').replaceChildren(...[1,2,3,4].map(i=>{const e=document.createElement('li');e.textContent=tr('p'+i);return e}));$('rm').textContent='';$('dm').textContent=tr('delme');$('dm').hidden=!(uid&&net.write&&rows?.some(r=>r.id===uid));$('rules').hidden=false;$('rules').firstElementChild.scrollTop=0;drawMod();$('rc').focus({preventScroll:true})}
// Для владельца: жалобы и список заблокированных
function drawMod(){$('rl').textContent=tr('rules')+(net.owner&&reps.length?' ('+tr('reports',reps.length)+')':'');if(!net.owner||$('rules').hidden){if(!net.owner)$('mod').replaceChildren();return}
 const el=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e},btn=(k,f,c)=>{const b=el('button',c,tr(k));b.type='button';b.onclick=f;return b},out=[el('h3','',reps.length?tr('reports',reps.length):tr('noreports'))];
 for(const q of reps){const d=el('div','rp'),a=el('div');d.append(el('b','',nickOf(q.w)||tr('player')),': '+q.t);if(rows?.find(r=>r.id===q.w)?.ms?.some(m=>m.i===q.i))a.append(btn('del',async()=>{await wipe({who:q.w,i:q.i});await dismiss(q)},'red'));if(q.w!==uid)a.append(btn(banned.has(q.w)?'unban':'ban',()=>setBan(q.w,!banned.has(q.w)),'red'));a.append(btn('dismiss',()=>dismiss(q)));d.append(a);out.push(d)}
 if(banned.size){out.push(el('h3','',tr('blocked',banned.size)));for(const id of banned){const d=el('div','rp'),a=el('div');d.append(el('b','',nickOf(id)||tr('player')));a.append(btn('unban',()=>setBan(id,false)));d.append(a);out.push(d)}}
 $('mod').replaceChildren(...out)}
async function setBan(id,on){if(!net.owner||repBusy)return;repBusy=true;try{const s=await db.doc('mod/state').get(),l=new Set(Array.isArray(s.data()?.banned)?s.data().banned:[]);on?l.add(id):l.delete(id);await db.doc('mod/state').set({banned:[...l]});banned=l}catch{$('rm').textContent=tr('savefail')}repBusy=false;drawMod();refresh();drawChat()}
async function dismiss(q){if(repBusy)return;repBusy=true;try{const s=await db.doc('reports/'+q.from).get(),l=(s.data()?.l||[]).map(x=>x.i===q.i&&x.w===q.w?{...x,done:1}:x);await db.doc('reports/'+q.from).set({l});reps=reps.filter(x=>x!==q)}catch{$('rm').textContent=tr('savefail')}repBusy=false;drawMod()}
async function report(x){if(repBusy||!uid)return;repBusy=true;try{const l=[...myRep,{w:x.who,i:x.i,t:x.t.slice(0,200),at:Math.round(now())}].slice(-50);await db.doc('reports/'+uid).set({l});myRep=l;chatErr=tr('reported')}catch{chatErr=tr('savefail')}repBusy=false;drawChat()}
let dsure=0;async function forget(){if(!dsure){$('dm').textContent=tr('delsure');dsure=setTimeout(()=>{dsure=0;$('dm').textContent=tr('delme')},4000);return}clearTimeout(dsure);dsure=0;
 if(sending)return;sending=true;try{for(const c of['chat','seen','reports'])await db.doc(c+'/'+uid).delete();store('chess-forget',1);store('chess-nick','');rows=rows.filter(r=>r.id!==uid);myRep=[];$('dm').hidden=true;$('rm').textContent=tr('deleted')}catch{$('rm').textContent=tr('delfail');$('dm').textContent=tr('delme')}sending=false;if(playing&&V)leave();else if(!playing)drawStart();drawOnline()}
function watchMod(){db.doc('mod/state').onSnapshot(s=>{const l=s.data()?.banned;banned=new Set(Array.isArray(l)?l.filter(x=>typeof x==='string'):[]);refresh();drawChat();drawMod()},()=>{});
 db.collection('reports').limit(500).onSnapshot(s=>{const v=s.docs.map(d=>({id:d.id,l:(Array.isArray(d.data().l)?d.data().l:[]).filter(q=>q&&typeof q.w==='string'&&typeof q.i==='string'&&typeof q.t==='string')}));myRep=v.find(d=>d.id===uid)?.l||[];reps=net.owner?v.flatMap(d=>d.l.filter(q=>!q.done).map(q=>({...q,from:d.id}))):[];drawChat();drawMod()},()=>{})}
// Никнейм живёт в chat/<id>.nick: спрашиваем один раз, сменить можно в чате
const nickOf=id=>{const n=rows?.find(r=>r.id===id)?.nick;return typeof n==='string'&&!breaks(n)?n.replace(/[\u0000-\u001f\u200b-\u200f\u202a-\u202e\u2060-\u2069]/g,'').slice(0,16):''};let nickDone=null;
function askNick(done){nickDone=done;$('nick').value=nickOf(uid)||load('chess-nick','')||'';$('ne').textContent='';$('agree').checked=okOf(uid)>=RULES;$('agree').parentNode.hidden=$('rr').hidden=okOf(uid)>=RULES;$('nok').textContent=playing?tr('save'):tr('enter');$('ask').hidden=false;$('nick').focus();$('nick').select()}
async function saveNick(){const n=$('nick').value.replace(/[\u0000-\u001f\u200b-\u200f\u202a-\u202e\u2060-\u2069]/g,'').replace(/\s+/g,' ').trim();if([...n].length<2){$('ne').textContent=tr('nshort');return}
 if(breaks(n)||!net.owner&&/адм[иі]н|admin|модер|moder|владелец|claude|anthropic/i.test(n)){$('ne').textContent=tr('nickbad');return}if(!$('agree').checked){$('ne').textContent=tr('needagree');return}
 if(!rows){$('ne').textContent=tr('nwait');return}if(rows.some(r=>r.id!==uid&&nickOf(r.id).toLowerCase()===n.toLowerCase())){$('ne').textContent=tr('ntaken');return}if(sending)return;
 sending=true;$('nok').disabled=true;try{await saveRow(uid,rows.find(r=>r.id===uid)?.ms||[],n,RULES);store('chess-nick',n);$('ask').hidden=true;const f=nickDone;nickDone=null;sending=false;f?.()}catch(e){$('ne').textContent=e?.code==='invalid_argument'?tr('viewonly'):tr('savefail')}sending=false;$('nok').disabled=false;drawChat()}
async function join(t){if(net.ready&&net.write&&uid&&(!nickOf(uid)||okOf(uid)<RULES)){const sw=team>=0&&t!==team;if(!sw||left()>0){askNick(()=>join(t));return}}
 return join2(t)}
async function join2(t){if(!net.ready||net.err&&!db)return;if(team>=0&&t!==team&&net.write&&uid&&game&&!game.over){if(left()<1||saving)return;if(sure3!==t){sure3=t;clearTimeout(sure3t);sure3t=setTimeout(()=>{sure3=-1;if(!playing)drawStart()},3500);drawStart();return}
  sure3=-1;clearTimeout(sure3t);saving=true;try{const v={g:game.id,team:t,ply:-1,m:0,at:Math.round(now()),sw:used()+1};await db.doc('votes/'+uid).set(v);votes=[...votes.filter(x=>x.id!==uid),{...v,id:uid}];team=t;enterGame()}catch(e){fail(e)}finally{saving=false}return}
 if(team>=0||!net.write||!uid){if(game)enterGame();else $('live').textContent=tr('notstarted');return}
 $('live').textContent=tr('joining');try{if(!game)await locked(async g=>g?null:freshGame([0,0]));if(!game){$('live').textContent=tr('creating');return}
  const v={g:game.id,team:t,ply:-1,m:0,at:Math.round(now()),sw:0};await db.doc('votes/'+uid).set(v);votes=[...votes.filter(x=>x.id!==uid),{...v,id:uid}];team=t;enterGame()}catch(e){fail(e)}}
const enterGame=()=>{msg=net.write?'':tr('watching');enterVote();G.gid=game.id};
let rows=null,user=null,chatErr='',sending=false,lastSay=0,sanMemo={};
const sanAt=(g,ply,m)=>{if(!game||g!==game.id||!(ply>=0&&ply<=game.ms.length))return'';const k=g+ply+'.'+m;if(k in sanMemo)return sanMemo[k];const S=replay(game.ms.slice(0,ply)).S,l=legal(S);return sanMemo[k]=l.includes(m)?toSan(S,m,l):''};
// Канал: 'all' общий, 0 белые, 1 чёрные. Командный чат показывает только текущую партию.
let tab=null,seen={all:null,0:null,1:null},shownTab=null;
const chan=x=>x.ch===0||x.ch===1?x.ch:'all',curTab=()=>tab==='all'||team<0?'all':team;
const feed=c=>allMs().filter(x=>chan(x)===c&&(c==='all'||game&&x.g===game.id)).slice(-120);
const allMs=()=>(rows||[]).filter(r=>!banned.has(r.id)).flatMap(r=>(Array.isArray(r.ms)?r.ms.slice(-60):[]).filter(x=>x&&typeof x.t==='string'&&typeof x.i==='string'&&(x.auto===1&&x.m||!breaks(x.t.slice(0,300)))).map(x=>({...x,who:r.id,at:Math.min(Number(x.at)||0,now()+6e4)}))).filter(x=>net.owner||!myRep.some(q=>q.i===x.i&&q.w===x.who)).sort((a,b)=>a.at-b.at||(a.i<b.i?-1:1));
function drawChat(){$('chat').hidden=!V;if(!V)return;$('renick').hidden=!net.write||!rows;$('renick').textContent=nickOf(uid)?tr('nick',nickOf(uid)):tr('choosenick');const L=$('log'),c=curTab(),same=c===shownTab,end=!same||L.scrollHeight-L.scrollTop-L.clientHeight<60,ms=feed(c),old=new Set(same?[...L.querySelectorAll('.m')].map(e=>e.dataset.i):[]),el=(t,c,x)=>{const e=document.createElement(t);if(c)e.className=c;if(x!=null)e.textContent=x;return e};
 shownTab=c;$('ct').textContent=c==='all'?tr('cAll'):c?tr('cB'):tr('cW');$('cs').textContent=c==='all'?tr('cAllS'):tr('cTeamS');
 if(rows)for(const k of['all',0,1]){const last=feed(k).at(-1)?.at||0;if(seen[k]===null||k===c)seen[k]=last;const b=$('t-'+k),n=k===c?0:feed(k).filter(x=>x.at>seen[k]&&x.who!==uid).length;b.setAttribute('aria-pressed',k===c);b.disabled=k!=='all'&&k!==team;b.textContent=k==='all'?tr('all'):TEAM[k];if(n&&!b.disabled)b.append(el('em','',n>99?'99+':n))}
 $('say').disabled=!net.write||!rows;$('say-f').lastElementChild.disabled=!net.write||!rows||sending;const bn=banned.has(uid);if(bn)$('say').disabled=$('say-f').lastElementChild.disabled=true;$('cn').hidden=!chatErr&&!bn;$('cn').textContent=bn?tr('bannedyou'):chatErr;$('say').placeholder=net.write?(c==='all'?tr('sayall'):tr('say')):tr('sayno');drawPush();
 const out=ms.map(x=>{const me=x.who===uid,b=el('div','m'+(me?' me':'')),hd=el('header'),ic=el('i',x.team===1?'b':'w');b.dataset.i=x.who+x.i;if(x.team===0||x.team===1){ic.innerHTML=svg(1);hd.append(ic)}
  hd.append(el('b','',nickOf(x.who)||tr('player')));const d=new Date(x.at),t=el('time','',(d.toDateString()===new Date().toDateString()?'':d.toLocaleDateString(LG,{day:'numeric',month:'short'})+', ')+d.toLocaleTimeString(LG,{hour:'2-digit',minute:'2-digit'}));hd.append(t);
  const sn=x.m?sanAt(x.g,x.ply,x.m):'';const ft=el('footer'),lk=(k,f)=>{const e=el('button','x',tr(k));e.type='button';e.onclick=f;ft.append(e)};if(me&&net.write||net.owner)lk('del',()=>wipe(x));if(!me&&net.write&&!net.owner)lk('report',()=>report(x));if(!me&&net.owner)lk('ban',e=>{if(e.target.dataset.s)setBan(x.who,true);else{e.target.dataset.s=1;e.target.textContent=tr('ban')+'?'}});
  b.append(hd,el('p','',x.auto===1&&sn?tr('callmsg',sn):x.t.slice(0,300)));queueMicrotask(()=>b.append(ft));
  if(sn){const live=canVote()&&x.ply===game.ms.length,done=live&&myVote()===x.m,g=el('button','go',tr(done?'yourvote':live?'votefor':'tip',sn));g.type='button';g.disabled=!live||done;g.onclick=()=>canVote()&&castVote(x.m);b.append(g)}
  return b});
 L.replaceChildren(...(out.length?out:[el('p','',rows?(c==='all'?tr('quiet'):tr('teamquiet')):tr('loading'))]));
 if(old.size)out.forEach(e=>{if(!old.has(e.dataset.i))an(e,[{opacity:0,transform:'translateY(14px) scale(.95)'},{opacity:1,transform:'none'}],{duration:260,easing:'ease-out'})});
 if(end||!old.size)L.scrollTop=L.scrollHeight;}
function drawPush(){const m=canVote()&&rows?myVote():0;$('push').hidden=!m;if(m)$('push').textContent=tr('call',toSan(game.pos,m,game.legal))}
const saveRow=async(id,ms,nick=nickOf(id),ok=okOf(id))=>{await db.doc('chat/'+id).set({ms,nick,ok});rows=[...rows.filter(r=>r.id!==id),{id,ms,nick,ok}]};
async function send(t,m){t=t.trim().slice(0,300);if(!t||sending||!rows||!net.write||!uid)return false;if(banned.has(uid)){chatErr=tr('bannedyou');drawChat();return false}if(!nickOf(uid)||okOf(uid)<RULES){askNick(()=>drawChat());return false}const br=m?'':breaks(t);if(br){chatErr=tr(br);drawChat();return false}if(Date.now()-lastSay<2000){chatErr=tr('slow');drawChat();return false}
 sending=true;chatErr='';let ok=false;try{const x={i:Date.now().toString(36)+Math.random().toString(36).slice(2,6),at:Math.round(now()),t,team,g:game.id};const c=curTab();if(c!=='all')x.ch=c;if(m)Object.assign(x,{auto:1,m,g:game.id,ply:game.ms.length});await saveRow(uid,[...(rows.find(r=>r.id===uid)?.ms||[]),x].slice(-60));lastSay=Date.now();ok=true}catch(e){chatErr=e?.code==='quota_exceeded'?tr('full'):tr('sendfail')}sending=false;await drawChat();if(ok)$('log').scrollTop=1e6;return ok}
async function wipe(x){if(sending)return;sending=true;try{const r=rows.find(r=>r.id===x.who);if(r)await saveRow(x.who,r.ms.filter(y=>y.i!==x.i));chatErr=''}catch{chatErr=tr('delfail')}sending=false;drawChat()}
// Кто на сайте: room знает открытые страницы, seen/<id> помнит каждого, кто заходил
let here=null,visitors=null;
function drawOnline(){const all=visitors?new Set([...visitors,...votes.map(v=>v.id),...(rows||[]).map(r=>r.id)]).size:0;document.querySelectorAll('.onl').forEach(e=>{e.replaceChildren();if(here!==null){const b=document.createElement('b');b.textContent=tr('online',here);e.append(b)}if(all){const s=document.createElement('span');s.textContent=tr('total',all);e.append(s)}e.hidden=!e.childNodes.length})}
async function presence(){const room=await window.claude?.use?.('room');if(room){room.presence({here:1}).catch(()=>{});room.onPeers(({peers})=>{here=Math.max(1,new Set(peers.filter(p=>p.kind==='viewer').map(p=>p.by||p.peer)).size);drawOnline()},()=>{here=null;drawOnline()})}
 if(!db)return;let marked=false;db.collection('seen').limit(1000).onSnapshot(s=>{if(s.metadata?.fromCache)return;visitors=s.docs.map(d=>d.id);if(!marked&&net.write&&uid){marked=true;if(!visitors.includes(uid)&&!load('chess-forget',0))db.doc('seen/'+uid).set({at:Math.round(now())}).catch(()=>{})}drawOnline()},()=>{})}
async function connect(resume){
 
 const slow=setTimeout(()=>{if(!net.ready){net.err='noconn';if(!playing)drawStart()}},10000);
 user=await window.claude?.use?.('user');db=await window.claude?.use?.('db')??null;
 if(!db){clearTimeout(slow);net.err='nodb';if(!playing)drawStart();return}
 uid=await user?.id()??null;net.owner=await user?.isOwner()??false;net.write=!!uid&&await user.can('data.write')!==false;presence();watchMod();
 let a=false,b=false;const up=()=>{if(a&&b&&!net.ready){net.ready=true;net.err='';clearTimeout(slow);refresh();if(resume&&game&&!playing)enterGame();return}if(net.ready)refresh()};
 const dead=()=>{clearTimeout(slow);net.err='lost';net.write=false;msg=tr(net.err);if(playing&&V)draw();else if(!playing)drawStart()};
 db.doc('games/current').onSnapshot(s=>{if(s.metadata?.fromCache&&!s.exists)return;rawGame=s.exists?s.data():null;if(judge()){a=true;up()}},dead);
 db.doc('safe/current').onSnapshot(s=>{if(s.metadata?.fromCache)return;safe=s.exists?parseGame(s.data()):null;if(judge()){a=true;up()}},()=>{safe=null;if(judge()){a=true;up()}});
 db.collection('votes').limit(1000).onSnapshot(s=>{if(s.metadata?.fromCache&&s.empty)return;votes=s.docs.map(d=>({...d.data(),id:d.id}));b=true;up()},dead);
 db.collection('chat').limit(1000).onSnapshot(s=>{if(s.metadata?.fromCache)return;rows=s.docs.map(d=>({...d.data(),id:d.id}));drawChat();if(playing)drawSide()},()=>{rows=null;chatErr=tr('chatdown');drawChat()})}
function open(g){V=false;G=g;tok++;busy=false;sel=-1;hint=0;flip=G.side;$('pop').hidden=true;$('pop').onclick=null;rebuild();show(true);if(d3){g3.forget();g3.turn(flip,true)}draw();if(!G.ms.length)intro();reply()}
const begin=(side,md)=>{open({side,mode:md,ms:[],over:null});save()};

// Ход касанием или перетаскиванием
const B=$('board');let orb=null,dr=null,viaPtr=false;
const at=e=>{if(d3){const{cell,pc}=g3.pick(e.clientX,e.clientY),ok=s=>s>=0&&moves.some(m=>FR(m)===sel&&TO(m)===s);if(dr?.mv)return cell;return sel>=0?ok(cell)?cell:ok(pc)?pc:pc>=0?pc:cell:pc>=0?pc:cell}const r=B.getBoundingClientRect(),x=Math.floor((e.clientX-r.left)/r.width*8),y=Math.floor((e.clientY-r.top)/r.height*8);if(x<0||y<0||x>7||y>7)return -1;return flip?(7-y)*16+7-x:y*16+x};
const tap=s=>{if(!mine())return;if(sel>=0&&s!==sel&&attempt(s,true))return;const p=pos.b[s];sel=p&&p>>3===pos.t&&s!==sel?s:-1;draw()};
B.addEventListener('pointerdown',e=>{if(e.target.closest('.pop')||e.button)return;viaPtr=true;focus3=-1;if(d3){const s=at(e),p=s>=0?pos.b[s]:0;if(!(mine()&&(p&&p>>3===pos.t||sel>=0&&moves.some(m=>FR(m)===sel&&TO(m)===s)))){orb={id:e.pointerId,x:e.clientX,y:e.clientY,s,mv:false};try{B.setPointerCapture(e.pointerId)}catch{}return}}if(!mine())return;const s=at(e),p=pos.b[s];if(p&&p>>3===pos.t){const was=sel===s;if(!was){sel=s;draw()}dr={s,was,id:e.pointerId,x:e.clientX,y:e.clientY,mv:false};try{B.setPointerCapture(e.pointerId)}catch{}}else tap(s)});
B.addEventListener('pointermove',e=>{if(orb&&e.pointerId===orb.id){const x=e.clientX-orb.x,y=e.clientY-orb.y;if(!orb.mv&&Math.hypot(x,y)<6)return;orb.mv=true;g3?.orbit(x,y);orb.x=e.clientX;orb.y=e.clientY;return}if(!dr||e.pointerId!==dr.id)return;const dx=e.clientX-dr.x,dy=e.clientY-dr.y;if(!dr.mv&&Math.hypot(dx,dy)<6)return;dr.mv=true;if(d3){g3.hold(dr.s,e.clientX,e.clientY);return}lastPc='';const el=$('pc').querySelector(`[data-p="${dr.s}"]`),r=B.getBoundingClientRect(),z=r.width/8;if(!el)return;el.classList.add('drag');el.style.left=e.clientX-r.left-z/2+'px';el.style.top=e.clientY-r.top-z/2+'px'});
B.addEventListener('pointerup',e=>{if(orb&&e.pointerId===orb.id){const o=orb;orb=null;if(!o.mv&&o.s>=0)tap(o.s);return}if(!dr||e.pointerId!==dr.id)return;const d=dr;if(d.mv){const t=at(e);dr=null;if(d3)g3.drop();if(!attempt(t,false)){if(d3)sel=-1;draw()}}else{dr=null;if(d.was){sel=-1;draw()}}});
B.addEventListener('pointercancel',()=>{orb=dr=null;g3?.drop();draw()});
$('sq').addEventListener('click',e=>{if(e.detail===0){const b=e.target.closest('[data-s]');if(b)tap(+b.dataset.s)}});

$('sq').addEventListener('focusin',e=>{const s=e.target.dataset.s,k=e.target.matches(':focus-visible')?+s:-1;if(d3&&k!==focus3){focus3=k;draw()}});
$('view').onclick=()=>{is3=!d3;store('chess-view3',is3);if(is3&&!g3){load3();draw();return}if(g3)g3.forget();setView(is3);draw()};
$('lang').onchange=e=>{store('chess-lang',e.target.value);setLang(e.target.value);for(const k in sanMemo)delete sanMemo[k];msg='';chatErr='';drawStart();drawMod();judge();drawOnline()};
$('g1').onclick=()=>guardFix(true);$('g2').onclick=()=>guardFix(false);
$('modes').onclick=e=>{const b=e.target.closest('button');if(!b)return;mode=+b.dataset.m;store('chess-mode',mode);show(false)};
document.querySelectorAll('.team').forEach(b=>b.onclick=()=>train?begin(+b.dataset.side,mode):join(+b.dataset.side));
$('cont').onclick=()=>open(G);
$('undo').onclick=()=>{G.ms.splice(bot()?-2:-1);sel=-1;hint=0;rebuild();save();draw()};
$('hint').onclick=async()=>{const t=++tok;busy=true;draw();$('stat').textContent=tr('searching');const m=await ask(G.ms,2);if(t!==tok)return;busy=false;hint=m;sel=-1;draw();$('stat').textContent=tr('try',toSan(pos,m,moves))};
$('flip').onclick=()=>{flip^=1;if(d3)g3.turn(flip);draw()};
$('snd').onclick=()=>{sound=!sound;store('chess-sound',sound);draw();beep(400)};
let sure=0;$('res').onclick=()=>{if(!sure){$('res').textContent=tr('suresign');sure=setTimeout(()=>{sure=0;$('res').textContent=tr('resign')},3000);return}clearTimeout(sure);sure=0;$('res').textContent=tr('resign');tok++;busy=false;const l=bot()?G.side:pos.t;finish({w:1-l,why:'resigned'})};
$('menu').onclick=()=>{if(V){leave();return}tok++;busy=false;show(false)};
$('say-f').onsubmit=async e=>{e.preventDefault();const t=$('say').value;if(await send(t))if($('say').value===t)$('say').value=''};
$('nf').onsubmit=e=>{e.preventDefault();saveNick()};for(const i of['rl','rr'])$(i).onclick=openRules;$('rc').onclick=()=>{$('rules').hidden=true};$('dm').onclick=forget;$('rules').onkeydown=e=>{if(e.key==='Escape')$('rc').click()};$('nno').onclick=()=>{$('ask').hidden=true;nickDone=null};$('ask').onkeydown=e=>{if(e.key==='Escape')$('nno').click()};for(const k of['all',0,1])$('t-'+k).onclick=()=>{tab=k==='all'?'all':'team';chatErr='';drawChat()};
$('s-game').onclick=()=>{side='game';drawSide()};$('s-hist').onclick=()=>{side='hist';drawSide()};
$('renick').onclick=()=>askNick(()=>drawChat());
$('push').onclick=()=>{const m=myVote();if(m)send(tr('callmsg',toSan(game.pos,m,game.legal)),m)};
$('tochat').onclick=()=>$('chat').scrollIntoView({behavior:calm.matches?'auto':'smooth',block:'end'});
$('train').onclick=()=>{train=!train;show(false)};
$('tally').onclick=e=>{const b=e.target.closest('[data-m]');if(b&&canVote())castVote(+b.dataset.m)};
$('fresh').onclick=async()=>{try{await locked(async g=>g&&g.over&&g.id===game.id?freshGame(g.score,{id:g.id,ms:g.ms}):null);refresh()}catch(e){fail(e)}};

var good=g=>{try{if(!g||!Array.isArray(g.ms))return false;const S=newPos();for(const m of g.ms){if(!legal(S).includes(m))return false;make(S,m)}return true}catch{return false}};
const boot=d=>{const g=d?.G||load('chess-game',null);if(good(g))G=g;train=!!d?.train;if(d?.say)$('say').value=d.say;if(d?.playing&&!d.V&&good(d.G))open(G);else show(false);connect(!!d?.V)};
setLang(load('chess-lang',''));if(is3)load3();const hot=window.claude?.hot;hot?.snapshot?.(()=>({G:V?load('chess-game',null):G,playing,V,train,say:$('say').value}));
hot?.ready?hot.ready(boot):boot(hot?.data);
}
</script>
</body>
</html>

