# language: Python 3.11, file: giftbot.py, target: Termux (aarch64)
import asyncio
import hashlib
import hmac
import json
import logging
import math
import os
import re
import sqlite3
import struct
import subprocess
import threading
import time
import traceback
import urllib.error
import urllib.parse
import urllib.request
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

import telethon
from telethon import TelegramClient, errors, events, functions, types
from telethon.tl.alltlobjects import tlobjects
from telethon.tl.tlobject import TLRequest
from urllib.parse import parse_qsl

logging.basicConfig(format="[%(levelname)s] %(name)s: %(message)s", level=logging.WARNING)

API_ID = int(os.getenv("API_ID", "3893395"))
API_HASH = os.getenv("API_HASH", "e2adbe11ee0f092ced6043c4e051fdda")
PHONE = os.getenv("PHONE", "")
SESSION = os.getenv("SESSION", "giftbot")

# 0 = official telegram servers (default), 1 = PearGram relay from dex
CLONE_DC = os.getenv("CLONE_DC", "0") == "1"
DC_ID = int(os.getenv("DC_ID", "2"))
DC_HOST = os.getenv("DC_HOST", "64.188.64.77")
DC_PORT = int(os.getenv("DC_PORT", "2398"))

BOT_TOKEN = os.getenv("BOT_TOKEN", "1780244030:7pssFqSqhJcVHab3C4NycqNM-82MLmK9XlC")
BOT_API_LIST = [x for x in (
    os.getenv("BOT_API", ""),
    "https://my-peargram-bot.duckdns.org",
    "https://api.telegram.org",
) if x]
APP_URL = os.getenv("APP_URL", "https://coinbob123321-code.github.io/Giftor/").rstrip("/")

MIN_STARS = float(os.getenv("MIN_STARS", "3000"))      # accepting is irreversible, real stars
MAX_STARS = int(os.getenv("MAX_STARS", "500000"))
WITHDRAW_AUTO = os.getenv("WITHDRAW_AUTO", "1")  # 1 = всё само, dep = само только в пределах депозитов, 0 = кнопки ✅/❌
POLL_SEC = int(os.getenv("POLL_SEC", "15"))
STARTUP_SCAN = os.getenv("STARTUP_SCAN", "1") == "1"  # accept offers that arrived while bot was off
DEBUG = os.getenv("DEBUG", "0") == "1"                # print every raw update type

DB_FILE = "done_offers.json"
PENDING_FILE = "pending_notify.json"
PENDING_TTL = 24 * 3600
OFFER_CTOR = 0x774278D4


class ResolveStarGiftOffer(TLRequest):
    # payments.resolveStarGiftOffer#e9ce781c flags:# decline:flags.0?true offer_msg_id:int = Updates
    # layout verified against TL_resolveStarGiftOffer.serializeToStream in dex
    CONSTRUCTOR_ID = 0xE9CE781C
    SUBCLASS_OF_ID = 0x8AF52AAC

    def __init__(self, offer_msg_id: int, decline: bool = False):
        self.offer_msg_id = offer_msg_id
        self.decline = decline

    def to_dict(self):
        return {"_": "ResolveStarGiftOffer", "offer_msg_id": self.offer_msg_id, "decline": self.decline}

    def _bytes(self):
        flags = 1 if self.decline else 0
        return b"".join((
            struct.pack("<I", self.CONSTRUCTOR_ID),
            struct.pack("<I", flags),
            struct.pack("<i", self.offer_msg_id),
        ))

    @classmethod
    def from_reader(cls, reader):
        flags = reader.read_int()
        offer_msg_id = reader.read_int()
        return cls(offer_msg_id, bool(flags & 1))

    @staticmethod
    def read_result(reader):
        return reader.tgread_object()


def jload(path, default):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)
    except Exception:
        return default


def jsave(path, obj):
    with open(path, "w", encoding="utf-8") as f:
        json.dump(obj, f)


DONE = set(jload(DB_FILE, []))
PENDING = jload(PENDING_FILE, [])
TRIED = {}
LOCK = asyncio.Lock()
BOT_USERNAME = ""
BOT_API = ""


def bot_call(method, payload, base=None, timeout=15):
    base = (base or BOT_API).rstrip("/")
    data = json.dumps(payload).encode()
    req = urllib.request.Request(
        f"{base}/bot{BOT_TOKEN}/{method}", data=data, headers={"Content-Type": "application/json"}
    )
    try:
        with urllib.request.urlopen(req, timeout=timeout) as r:
            return json.loads(r.read().decode())
    except urllib.error.HTTPError as e:
        try:
            return json.loads(e.read().decode())
        except Exception:
            return {"ok": False, "description": f"HTTP {e.code}"}
    except Exception as e:
        return {"ok": False, "description": repr(e)}


STATS_URL = os.getenv("STATS_URL", "")  # пусто = поднимется cloudflared туннель


def app_url(**params):
    if STATS_URL:
        params["api"] = STATS_URL
    return APP_URL + "/" + ("?" + urllib.parse.urlencode(params) if params else "")


def make_auth(uid, ts=None):
    """подписанный вход для клонов tg, где апп не получает initData"""
    body = f"{uid}.{ts or int(time.time())}"
    return body + "." + hmac.new(BOT_TOKEN.encode(), b"auth:" + body.encode(), hashlib.sha256).hexdigest()[:32]


def check_auth(raw):
    try:
        uid, ts, _ = str(raw).split(".")
        good = hmac.compare_digest(make_auth(int(uid), int(ts)).encode(), str(raw).encode())
        if not good or time.time() - int(ts) > 7 * 86400:
            return None
    except ValueError:
        return None
    row = db("SELECT username, name FROM users WHERE id=?", (int(uid),))
    username, name = row[0] if row else (None, None)
    return {"id": int(uid), "username": username, "first_name": name or ""}


def claim_link(dep_id, amount, uid):
    return app_url(dep=dep_id, amt=amount, auth=make_auth(uid))


def bot_notify(chat_id, dep_id, amount):
    text = f"✅ пополнение успешно, оффер принят\n+{amount:g} ★ — нажми «Зачислить»"
    kb = {"inline_keyboard": [[{"text": "Зачислить", "web_app": {"url": claim_link(dep_id, amount, chat_id)}}]]}
    return bot_call("sendMessage", {"chat_id": chat_id, "text": text, "reply_markup": kb})


GREETING = os.getenv("GREETING", "🎁 Добро пожаловать в GiftUp!\n\n"
                     "Здесь можно пополнить баланс звёздами через оффер, играть в мини-аппе "
                     "и выводить выигрыш обратно в звёзды.\n\n"
                     "Перед началом прочитай инструкции по кнопкам ниже 👇")
BTN_TEXT = os.getenv("BTN_TEXT", "Открыть мини апп")


def welcome_kb(chat_id):
    return {"inline_keyboard": [
        [{"text": BTN_TEXT, "web_app": {"url": app_url(auth=make_auth(chat_id))}}],
        [{"text": "📥 Как пополнить", "callback_data": "h:dep"}],
        [{"text": "📤 Как вывести", "callback_data": "h:wd"}],
    ]}


def remember_button(chat_id, res, kind):
    if res.get("ok"):
        db("INSERT OR REPLACE INTO btns VALUES(?,?,?)", (chat_id, res["result"]["message_id"], kind))


def refresh_buttons():
    """адрес туннеля меняется при каждом запуске: переписываем уже отправленные кнопки"""
    for chat_id, msg_id, kind in db("SELECT chat, msg_id, kind FROM btns ORDER BY msg_id DESC LIMIT 300"):
        kb = welcome_kb(chat_id)
        if kind == "app":
            kb = {"inline_keyboard": kb["inline_keyboard"][:1]}
        r = bot_call("editMessageReplyMarkup", {"chat_id": chat_id, "message_id": msg_id, "reply_markup": kb})
        if not r.get("ok"):
            print(f"[buttons] {chat_id}/{msg_id}: {r.get('description')}")
        time.sleep(0.1)


def bot_welcome(chat_id):
    kb = welcome_kb(chat_id)
    # поддержка ссылкой в тексте: клон отклоняет такой URL в кнопке (BUTTON_URL_INVALID)
    text = f"{GREETING}\n\n💬 Поддержка: {SUPPORT_URL}"
    res = bot_call("sendMessage", {"chat_id": chat_id, "text": text, "reply_markup": kb})
    remember_button(chat_id, res, "start")
    return res


# ---------- stats ----------
PORT = int(os.getenv("STATS_PORT", "8787"))
ORIGIN = os.getenv("APP_ORIGIN", "https://coinbob123321-code.github.io")

_lock = threading.Lock()
_db = sqlite3.connect("stats.db", check_same_thread=False)
_db.executescript("""
CREATE TABLE IF NOT EXISTS users(id INTEGER PRIMARY KEY, username TEXT, name TEXT,
  first_seen INT, last_seen INT, opens INT DEFAULT 0, balance REAL);
CREATE TABLE IF NOT EXISTS events(eid TEXT PRIMARY KEY, uid INT, type TEXT,
  bet REAL, win REAL, game TEXT, ts INT);
""")


_db.execute("CREATE TABLE IF NOT EXISTS takes(id INTEGER PRIMARY KEY AUTOINCREMENT, uid INT,"
            " amount REAL, ts INT, done INT DEFAULT 0)")
ONLINE = {}  # uid -> время последнего пинга из мини аппа
WAIT = {}    # чат админа -> uid, у которого забираем


def is_online(uid):
    return time.time() - ONLINE.get(uid, 0) < 40


def pending_takes(uid):
    with _lock:
        return _db.execute("SELECT id, amount FROM takes WHERE uid=? AND done=0", (uid,)).fetchall()


def real_balance(uid, reported):
    if reported is None:
        return None
    return max(0.0, round(reported - sum(a for _, a in pending_takes(uid)), 2))


def take_balance(uid, text):
    with _lock:
        row = _db.execute("SELECT balance FROM users WHERE id=?", (uid,)).fetchone()
    bal = real_balance(uid, row[0]) if row else None
    if bal is None:
        return "баланс неизвестен: юзер ещё не открывал обновлённый апп"
    raw = text.strip().lower().replace(",", ".")
    amount = bal if raw in ("всё", "все") else round(num(raw), 2)
    if not 0 < amount <= bal:
        return f"не получилось: нужно число от 0.01 до {bal:g} (или «всё»)"
    with _lock, _db:
        _db.execute("INSERT INTO takes(uid, amount, ts) VALUES(?,?,?)", (uid, amount, int(time.time())))
    add_event(f"take:{uid}:{time.time_ns()}", uid, "take", bet=amount)
    when = "спишется сейчас" if is_online(uid) else "спишется, когда откроет апп"
    return f"✅ забрано {amount:g} ★, {when}. остаток: {bal - amount:g} ★"


_db.execute("CREATE TABLE IF NOT EXISTS wd(id INTEGER PRIMARY KEY AUTOINCREMENT, uid INT, slug TEXT,"
            " amount INT, status TEXT, msg_id INT, ahash INT, next INT DEFAULT 0, warned INT DEFAULT 0)")
WD_LOCK = threading.Lock()
_db.execute("CREATE TABLE IF NOT EXISTS btns(chat INT, msg_id INT, kind TEXT, PRIMARY KEY(chat, msg_id))")
TRIES = {}  # id вывода -> сколько раз подряд не вышло
DAY_LIMIT = int(os.getenv("DAY_LIMIT", "20000"))  # вывод на человека за 24 часа
try:
    _db.execute("ALTER TABLE wd ADD COLUMN ts INT DEFAULT 0")
    with _db:  # старые заявки считаем сделанными сейчас
        _db.execute("UPDATE wd SET ts=?", (int(time.time()),))
except sqlite3.OperationalError:
    pass
try:
    _db.execute("ALTER TABLE wd ADD COLUMN err TEXT DEFAULT ''")
except sqlite3.OperationalError:
    pass


def db(q, args=()):
    with _lock, _db:
        return _db.execute(q, args).fetchall()


def wd_set(wid, **kw):
    db(f"UPDATE wd SET {','.join(k + '=?' for k in kw)} WHERE id=?", (*kw.values(), wid))


def wd_request(uid, link, amount, reported):
    m = re.fullmatch(r"(?:https?://)?(?:t\.me|pear-me\.duckdns\.org)/nft/([A-Za-z0-9_-]+)/?(?:\?\S*)?", str(link).strip())
    if not m:
        return False, "нужна ссылка вида t.me/nft/Name-123"
    try:
        amount = float(amount)
    except (TypeError, ValueError):
        return False, "введи сумму"
    if amount != amount or amount % 1 or not MIN_STARS <= amount <= DAY_LIMIT:
        return False, f"целое число от {MIN_STARS:g} до {DAY_LIMIT}"
    amount = int(amount)
    with WD_LOCK:
        # accepted: звёзды уже выплачены, зависший возврат NFT не должен блокировать новые выводы
        old = db("SELECT status, err FROM wd WHERE uid=? AND status NOT IN ('done','failed','accepted')", (uid,))
        if old:
            return False, f"есть незавершённый вывод: {old[0][0]} {old[0][1] or ''}"
        used, first = db("SELECT COALESCE(SUM(amount),0), MIN(ts) FROM wd "
                         "WHERE uid=? AND status!='failed' AND ts>?", (uid, int(time.time()) - 86400))[0]
        if used + amount > DAY_LIMIT:
            free = time.strftime("%d.%m %H:%M", time.localtime(first + 86400)) if first else ""
            return False, (f"лимит {DAY_LIMIT} ★ за 24 часа. выведено {used}, осталось {max(0, DAY_LIMIT - used)}"
                           + (f", часть освободится {free}" if free else ""))
        bal = real_balance(uid, num(reported))
        if amount > bal:
            return False, f"доступно только {bal:g} ★"
        dep = db("SELECT COALESCE(SUM(win),0) FROM events WHERE uid=? AND type='deposit'", (uid,))[0][0]
        out = db("SELECT COALESCE(SUM(amount),0) FROM wd WHERE uid=? AND status IN ('done','accepted')", (uid,))[0][0]
        auto = WITHDRAW_AUTO == "1" or (WITHDRAW_AUTO == "dep" and amount <= dep - out)
        db("UPDATE users SET balance=? WHERE id=?", (num(reported), uid))
        db("INSERT INTO takes(uid, amount, ts) VALUES(?,?,?)", (uid, amount, int(time.time())))
        db("INSERT INTO wd(uid, slug, amount, status, ts) VALUES(?,?,?,?,?)",
           (uid, m.group(1), amount, "new" if auto else "ask", int(time.time())))
    return True, "заявка принята, жди оффер от кассира" if auto else "заявка на проверке, потом придёт оффер"


def num(v):
    try:
        v = float(v)
    except (TypeError, ValueError):
        return 0.0
    return v if math.isfinite(v) and 0 <= v <= 1e9 else 0.0


def stats_touch(user, opened=False):
    now = int(time.time())
    name = f"{user.get('first_name', '')} {user.get('last_name', '')}".strip()
    with _lock, _db:
        _db.execute("INSERT OR IGNORE INTO users(id, first_seen) VALUES(?,?)", (user["id"], now))
        _db.execute("UPDATE users SET username=?, name=?, last_seen=?, opens=opens+? WHERE id=?",
                    (user.get("username"), name, now, int(opened), user["id"]))


def add_event(eid, uid, kind, bet=0.0, win=0.0, game=""):
    with _lock, _db:
        _db.execute("INSERT OR IGNORE INTO events VALUES(?,?,?,?,?,?,?)",
                    (eid, uid, kind, bet, win, game, int(time.time())))


def stats_deposit(uid, dep_id, amount):
    with _lock, _db:
        _db.execute("INSERT OR IGNORE INTO users(id, first_seen, last_seen) VALUES(?,?,?)",
                    (uid, int(time.time()), int(time.time())))
    add_event(dep_id, uid, "deposit", win=amount)


_db.execute("CREATE TABLE IF NOT EXISTS bans(id INTEGER PRIMARY KEY, until INT)")


def ban_until(uid):
    """None = не забанен, 0 = навсегда, иначе unix-время конца"""
    with _lock:
        row = _db.execute("SELECT until FROM bans WHERE id=?", (uid,)).fetchone()
    if not row or (row[0] and row[0] <= time.time()):
        return None
    return row[0]


def set_ban(uid, seconds=None):
    with _lock, _db:
        if seconds is None:
            _db.execute("DELETE FROM bans WHERE id=?", (uid,))
        else:
            until = int(time.time()) + seconds if seconds else 0
            _db.execute("INSERT OR REPLACE INTO bans VALUES(?,?)", (uid, until))


def ban_text(uid):
    until = ban_until(uid)
    if until is None:
        return "нет"
    return "навсегда" if until == 0 else "до " + time.strftime("%d.%m %H:%M", time.localtime(until))


def import_old_users():
    ids = set()
    for dep in jload("done_offers.json", []):
        tail = str(dep).rsplit("u", 1)[-1]
        if tail.isdigit():
            ids.add(int(tail))
    ids |= {int(x["chat"]) for x in jload("pending_notify.json", [])}
    with _lock, _db:
        _db.executemany("INSERT OR IGNORE INTO users(id) VALUES(?)", [(i,) for i in ids])


def user_list(offset=0):
    with _lock:
        rows = _db.execute("SELECT id, name, username FROM users ORDER BY last_seen DESC LIMIT 21 OFFSET ?",
                           (offset,)).fetchall()
    kb = [[{"text": f"{'⛔ ' if ban_until(i) is not None else ''}{n or i} @{u or '-'}",
            "callback_data": f"u:{i}"}] for i, n, u in rows[:20]]
    nav = []
    if offset:
        nav.append({"text": "◀", "callback_data": f"p:{max(0, offset - 20)}"})
    if len(rows) > 20:
        nav.append({"text": "▶", "callback_data": f"p:{offset + 20}"})
    return {"inline_keyboard": kb + ([nav] if nav else [])}


def user_buttons(uid):
    def b(text, data):
        return {"text": text, "callback_data": data}
    return {"inline_keyboard": [
        [b("бан 1ч", f"b:{uid}:3600"), b("бан 24ч", f"b:{uid}:86400")],
        [b("бан 7д", f"b:{uid}:604800"), b("бан навсегда", f"b:{uid}:0")],
        [b("разбан", f"x:{uid}"), b("обновить", f"u:{uid}")],
        [b("💰 забрать баланс", f"t:{uid}")],
        [b("к списку", "p:0")],
    ]}


def user_card(uid):
    return "".join(stats_report(f"/stats {uid}"))[:3500] + f"\nбан: {ban_text(uid)}"


async def help_text(kind):
    me = await client.get_me()
    who = f"@{me.username}" if me.username else me.first_name
    if kind == "dep":
        return ("📥 КАК ПОПОЛНИТЬ\n\n"
                f"1. Открой профиль кассира: {who}.\n"
                "2. Зайди в раздел «Подарки» и выбери NFT-подарок.\n"
                "3. Нажми «Предложить купить» (оффер).\n"
                f"4. Укажи цену в звёздах: от {MIN_STARS:g} до {MAX_STARS} ★ и отправь.\n"
                "5. Кассир примет оффер сам: звёзды спишутся у тебя, а подарок перейдёт тебе.\n"
                "6. Бот пришлёт сообщение с кнопкой «Зачислить». Нажми её, и баланс пополнится.\n\n"
                "⚠️ Оффер меньше или больше лимита не принимается.\n"
                "Если бот молчит, нажми /start. Не пришло за 10 минут: напиши в поддержку.")
    return ("📤 КАК ВЫВЕСТИ\n\n"
            "1. Нужен свой NFT-подарок, на который разрешены офферы.\n"
            "2. Скопируй ссылку на него (вида …/nft/Name-123).\n"
            "3. Открой мини-апп по кнопке из /start и нажми «Вывести».\n"
            f"4. Вставь ссылку и сумму: от {MIN_STARS:g} ★, не больше баланса.\n"
            "5. Нажми «Отправить оффер».\n"
            f"6. Открой чат с кассиром {who} и прими оффер: звёзды придут тебе.\n"
            "7. NFT кассир вернёт тебе. Не пришёл за 10 минут: напиши в поддержку.\n\n"
            f"⚠️ Лимит: {DAY_LIMIT} ★ за 24 часа на все выводы вместе.\n"
            "Одновременно можно отправить только одну заявку. Оффер действует 24 часа, "
            "если не принять, сумма вернётся на баланс.")


async def handle_callback(cq):
    loop = asyncio.get_running_loop()
    me = await client.get_me()
    admin = ADMIN_ID or me.id

    async def api(method, payload):
        return await loop.run_in_executor(None, bot_call, method, payload)

    if cq.get("data") in ("h:dep", "h:wd"):  # инструкции доступны всем
        await api("answerCallbackQuery", {"callback_query_id": cq["id"]})
        await api("sendMessage", {"chat_id": cq["from"]["id"], "text": await help_text(cq["data"][2:])})
        return

    if cq["from"]["id"] != admin:
        await api("answerCallbackQuery", {"callback_query_id": cq["id"], "text": "нет доступа"})
        return
    await api("answerCallbackQuery", {"callback_query_id": cq["id"]})
    kind, *args = cq.get("data", "").split(":")
    if kind == "p":
        await api("sendMessage", {"chat_id": admin, "text": "юзеры:", "reply_markup": user_list(int(args[0]))})
        return
    if kind == "wr":
        TRIES.pop(int(args[0]), None)
        db("UPDATE wd SET next=0, warned=0 WHERE id=? AND status='accepted'", (int(args[0]),))
        return await api("sendMessage", {"chat_id": admin, "text": "пробую ещё раз"})
    if kind == "wz":
        row = db("SELECT uid, slug, amount FROM wd WHERE id=? AND status='accepted'", (int(args[0]),))
        if not row:
            return await api("sendMessage", {"chat_id": admin, "text": "заявка уже закрыта"})
        uid, slug, amount = row[0]
        wd_set(int(args[0]), status="done", err="закрыт админом")
        add_event(f"wd:{args[0]}", uid, "withdraw", bet=amount)
        return await api("sendMessage", {"chat_id": admin, "text": f"#{args[0]} закрыт. если NFT {slug} ещё у кассира, передай его юзеру {uid} вручную"})
    if kind == "wx":
        row = db("SELECT uid, amount, status, msg_id, ahash FROM wd WHERE id=?", (int(args[0]),))
        if not row or row[0][2] in ("done", "failed", "accepted"):
            return await api("sendMessage", {"chat_id": admin, "text": "эту заявку отменять нельзя"})
        uid, amount, status, msg_id, ahash = row[0]
        if status == "offered":
            m = await client.get_messages(types.InputPeerUser(uid, ahash), ids=msg_id)
            if getattr(getattr(m, "action", None), "accepted", False):
                return await api("sendMessage", {"chat_id": admin, "text": "оффер уже принят, отмены нет"})
        await wd_fail(int(args[0]), uid, amount, "отменён админом")
        return await api("sendMessage", {"chat_id": admin, "text": "отменено, баланс вернётся"})
    if kind in ("wy", "wn"):
        wid = int(args[0])
        row = db("SELECT uid, amount, status FROM wd WHERE id=?", (wid,))
        if not row or row[0][2] not in ("ask", "wait"):
            return
        if kind == "wy":
            wd_set(wid, status="new")
        else:
            await wd_fail(wid, row[0][0], row[0][1], "отклонён админом")
        return
    WAIT.pop(admin, None)
    if kind == "t":
        WAIT[admin] = int(args[0])
        await api("sendMessage", {"chat_id": admin, "text": "сколько забрать? напиши число или «всё»"})
        return
    if kind not in ("u", "b", "x"):
        return
    uid = int(args[0])
    if kind == "b":
        set_ban(uid, int(args[1]))
    elif kind == "x":
        set_ban(uid)
    await api("sendMessage", {"chat_id": admin, "text": user_card(uid), "reply_markup": user_buttons(uid)})


def check_init_data(raw):
    data = dict(parse_qsl(raw, keep_blank_values=True))
    got = data.pop("hash", "")
    check = "\n".join(f"{k}={v}" for k, v in sorted(data.items()))
    secret = hmac.new(b"WebAppData", BOT_TOKEN.encode(), hashlib.sha256).digest()
    want = hmac.new(secret, check.encode(), hashlib.sha256).hexdigest()
    if not hmac.compare_digest(want.encode(), got.encode()):
        return None
    if time.time() - int(data.get("auth_date", 0)) > 86400:
        return None
    return json.loads(data.get("user", "null"))


class Handler(BaseHTTPRequestHandler):
    timeout = 10

    def reply(self, code, data=None):
        out = json.dumps(data).encode() if data is not None else b""
        self.send_response(code)
        self.send_header("Access-Control-Allow-Origin", ORIGIN)
        self.send_header("Access-Control-Allow-Headers", "Content-Type")
        self.send_header("Access-Control-Allow-Methods", "POST, OPTIONS")
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(out)))
        self.end_headers()
        self.wfile.write(out)

    def do_OPTIONS(self):
        self.reply(204)

    def do_POST(self):
        try:
            size = int(self.headers.get("Content-Length", 0))
            if self.path not in ("/track", "/withdraw") or not 0 < size <= 8192:
                return self.reply(400)
            body = json.loads(self.rfile.read(size))
            user = check_init_data(body.get("initData") or "") or check_auth(body.get("auth"))
            if not user:
                return self.reply(403)
            until = ban_until(user["id"])
            if self.path == "/withdraw":
                print(f"[withdraw] запрос от {user['id']}: {body.get('amount')} {body.get('link')}")
                stats_touch(user)
                if until is not None:
                    return self.reply(200, {"ok": False, "msg": "ты забанен"})
                with _lock, _db:
                    _db.executemany("UPDATE takes SET done=1 WHERE id=? AND uid=?",
                                    [(int(i), user["id"]) for i in body.get("ack", [])[:100]])
                ok, msg = wd_request(user["id"], body.get("link"), body.get("amount"), body.get("balance"))
                print(f"[withdraw] ответ: {ok} {msg}")
                return self.reply(200, {"ok": ok, "msg": msg})
            kind = body.get("type") if until is None else "banned"
            stats_touch(user, opened=kind == "open")
            ONLINE[user["id"]] = time.time()
            ack = [int(i) for i in body.get("ack", [])[:100]]
            with _lock, _db:
                _db.executemany("UPDATE takes SET done=1 WHERE id=? AND uid=?", [(i, user["id"]) for i in ack])
            if body.get("balance") is not None and until is None:
                with _lock, _db:
                    _db.execute("UPDATE users SET balance=? WHERE id=?", (num(body["balance"]), user["id"]))
            if kind == "game":
                add_event(f"{user['id']}:{str(body['eid'])[:64]}", user["id"], "game",
                          num(body.get("bet")), num(body.get("win")), str(body.get("game", ""))[:32])
            self.reply(200, {"banned": until is not None, "until": until or 0,
                             "takes": pending_takes(user["id"]) if until is None else []})
        except Exception as e:
            print(f"[stats] {e!r}")
            self.reply(400)

    def log_message(self, *args):
        pass


def stats_start():
    srv = ThreadingHTTPServer(("127.0.0.1", PORT), Handler)
    threading.Thread(target=srv.serve_forever, daemon=True).start()
    print(f"[stats] listening on :{PORT}")
    if not STATS_URL:
        tunnel_start()


def tunnel_start():
    try:
        p = subprocess.Popen(["cloudflared", "tunnel", "--url", f"http://127.0.0.1:{PORT}"],
                             stdout=subprocess.DEVNULL, stderr=subprocess.PIPE, text=True)
    except FileNotFoundError:
        print("[tunnel] нет cloudflared -> pkg install cloudflared")
        return
    ready = threading.Event()

    def read():
        global STATS_URL
        for line in p.stderr:
            m = re.search(r"https://[a-z0-9-]+\.trycloudflare\.com", line)
            if m and "api.trycloudflare" not in m.group(0):
                STATS_URL = m.group(0)
                print(f"[tunnel] {STATS_URL}")
                ready.set()

    threading.Thread(target=read, daemon=True).start()
    if not ready.wait(30):
        print("[tunnel] адрес не получен за 30с")


def chunks(lines, limit=3500):
    out = ""
    for line in lines:
        if out and len(out) + len(line) > limit:
            yield out
            out = ""
        out += line + "\n"
    if out:
        yield out


def day(ts):
    return time.strftime("%d.%m %H:%M", time.localtime(ts or 0))


def stats_report(text):
    arg = text.split()[1:]
    uid = int(arg[0]) if arg and arg[0].isdigit() else None
    now = int(time.time())
    q = """SELECT u.id, u.username, u.name, u.first_seen, u.last_seen, u.opens, u.balance,
      COALESCE(SUM(CASE WHEN e.type='deposit' THEN e.win END),0),
      COUNT(CASE WHEN e.type='game' THEN 1 END),
      COALESCE(SUM(CASE WHEN e.type='game' THEN e.bet END),0),
      COALESCE(SUM(CASE WHEN e.type='game' THEN e.win END),0)
      FROM users u LEFT JOIN events e ON e.uid=u.id GROUP BY u.id ORDER BY u.last_seen DESC"""
    with _lock:
        rows = _db.execute(q).fetchall()
        last = _db.execute("SELECT type, bet, win, game, ts FROM events WHERE uid=? ORDER BY ts DESC LIMIT 20",
                           (uid,)).fetchall() if uid else []
    if uid:
        rows = [r for r in rows if r[0] == uid]
        if not rows:
            return ["юзер не найден"]
    lines = []
    if not uid:
        lines += [
            "📊 статистика",
            f"юзеров: {len(rows)}",
            f"онлайн сейчас: {sum(1 for r in rows if is_online(r[0]))}",
            f"активных за 24ч: {sum(1 for r in rows if now - (r[4] or 0) < 86400)}",
            f"активных за 7д: {sum(1 for r in rows if now - (r[4] or 0) < 7 * 86400)}",
            f"открывали апп: {sum(1 for r in rows if r[5])}",
            f"балансы всего: {sum(real_balance(r[0], r[6]) or 0 for r in rows):g} ★",
            f"пополнения: {sum(r[7] for r in rows):g} ★",
            f"игр: {sum(r[8] for r in rows)}",
            f"ставки: {sum(r[9] for r in rows):g} ★",
            f"выигрыши: {sum(r[10] for r in rows):g} ★",
            f"ставки минус выигрыши: {sum(r[9] - r[10] for r in rows):g} ★",
            "",
        ]
    for i, un, name, first, seen, opens, bal, dep, games, bet, win in rows:
        bal = real_balance(i, bal)
        lines.append(
            f"{'🟢 ' if is_online(i) else ''}👤 {name or '?'} @{un or '-'} (id {i})\n"
            f"баланс: {'?' if bal is None else f'{bal:g}'} | деп: {dep:g}\n"
            f"игр: {games} | ставки: {bet:g} | выиграл: {win:g}\n"
            f"открытий: {opens} | первый: {day(first)} | был: {day(seen)}\n")
    for kind, bet, win, game, ts in last:
        lines.append(f"{day(ts)} {kind} {game} ставка {bet:g} → {win:g}")
    return list(chunks(lines))


client = TelegramClient(SESSION, API_ID, API_HASH)
if CLONE_DC:
    client.session.set_dc(DC_ID, DC_HOST, DC_PORT)


def to_ts(v):
    if v is None:
        return 0.0
    if hasattr(v, "timestamp"):
        return v.timestamp()
    return float(v)


def offer_amount(action):
    p = action.price
    stars = getattr(p, "amount", p)
    nanos = getattr(p, "nanos", 0) or 0
    return round(float(stars) + nanos / 1e9, 2)


async def notify(buyer, dep_id, amount):
    loop = asyncio.get_running_loop()
    if not BOT_API:
        try:
            await client.send_message(buyer, f"✅ оффер принят, +{amount:g} ★\n{claim_link(dep_id, amount, buyer)}")
        except Exception as e:
            print(f"[userbot dm fail] {e!r}")
        return False
    res = await loop.run_in_executor(None, bot_notify, buyer, dep_id, amount)
    if res.get("ok"):
        print(f"[bot] sent to {buyer}")
        return True
    print(f"[bot] fail {buyer}: {res.get('description')}")
    PENDING.append({"chat": buyer, "dep": dep_id, "amt": amount, "ts": int(time.time())})
    jsave(PENDING_FILE, PENDING)
    try:
        await client.send_message(
            buyer,
            f"оффер принят ✅ +{amount:g} ★\nоткрой @{BOT_USERNAME} и нажми Start, зачисление придёт туда автоматически",
        )
    except Exception as e:
        print(f"[userbot dm fail] {e!r}")
    return False


async def pending_loop():
    while True:
        await asyncio.sleep(20)
        if not BOT_API:
            continue
        now = time.time()
        keep = []
        for it in PENDING:
            if now - it["ts"] > PENDING_TTL:
                continue
            res = await asyncio.get_running_loop().run_in_executor(
                None, bot_notify, it["chat"], it["dep"], it["amt"]
            )
            if res.get("ok"):
                print(f"[pending ok] {it['dep']}")
            else:
                keep.append(it)
        if len(keep) != len(PENDING):
            PENDING[:] = keep
            jsave(PENDING_FILE, PENDING)


# ---------- extra commands (offer logic untouched) ----------
CHANNEL_URL = os.getenv("CHANNEL_URL", "https://pear-me.duckdns.org/GIFTOR")
SUPPORT_URL = os.getenv("SUPPORT_URL", "http://pear-me.duckdns.org/RSupport")
ADMIN_ID = int(os.getenv("ADMIN_ID", "0"))  # 0 = the userbot account itself

COMMANDS = {
    "start": "запустить бота",
    "app": "открыть мини апп",
    "deposit": "как пополнить",
    "withdraw": "как вывести",
    "channel": "наш канал",
    "support": "поддержка",
    "id": "мой ID",
    "help": "список команд",
}


def bot_send(chat_id, text, button=None):
    payload = {"chat_id": chat_id, "text": text}
    if button:
        payload["reply_markup"] = {"inline_keyboard": [[button]]}
    return bot_call("sendMessage", payload)


async def run_command(chat, cmd, full):
    loop = asyncio.get_running_loop()
    me = await client.get_me()
    button = None
    if cmd == "app":
        text = "мини апп:"
        button = {"text": BTN_TEXT, "web_app": {"url": app_url(auth=make_auth(chat))}}
    elif cmd in ("deposit", "withdraw"):
        text = await help_text("dep" if cmd == "deposit" else "wd")
    elif cmd == "channel":
        text = "все новости о проекте:"
        button = {"text": "Подписаться", "url": CHANNEL_URL}
    elif cmd == "support":
        text = f"напиши нам: {SUPPORT_URL}"
    elif cmd == "id":
        text = f"твой ID: {chat}"
    elif cmd == "wd" and chat == (ADMIN_ID or me.id):
        rows = db("SELECT id, uid, amount, slug, status, err FROM wd WHERE status NOT IN ('done','failed')")
        for wid, uid, amount, slug, status, err in rows:
            await tell(chat, f"#{wid}: {amount} ★, юзер {uid}, {slug}\nстатус: {status}\nошибка: {err or 'нет'}",
                       [[{"text": "повторить возврат", "callback_data": f"wr:{wid}"}],
                        [{"text": "закрыть (баланс не возвращать)", "callback_data": f"wz:{wid}"}]]
                       if status == "accepted" else
                       [[{"text": "отменить и вернуть баланс", "callback_data": f"wx:{wid}"}]])
        if not rows:
            await tell(chat, "незавершённых выводов нет")
        return
    elif cmd == "stats" and chat == (ADMIN_ID or me.id):
        arg = full.split()[1:]
        if arg and arg[0].isdigit():
            uid = int(arg[0])
            await loop.run_in_executor(None, bot_call, "sendMessage",
                                       {"chat_id": chat, "text": user_card(uid), "reply_markup": user_buttons(uid)})
            return
        for part in stats_report("/stats"):
            await loop.run_in_executor(None, bot_send, chat, part)
        await loop.run_in_executor(None, bot_call, "sendMessage",
                                   {"chat_id": chat, "text": "управление:", "reply_markup": user_list()})
        return
    else:
        text = "команды:\n" + "\n".join(f"/{k} — {v}" for k, v in COMMANDS.items())
    r = await loop.run_in_executor(None, bot_send, chat, text, button)
    if cmd == "app":
        remember_button(chat, r, "app")
    print(f"[bot] /{cmd} from {chat}: {r.get('ok')} {r.get('description', '')}")


async def bot_updates_loop():
    loop = asyncio.get_running_loop()
    offset = 0
    await loop.run_in_executor(None, bot_call, "deleteWebhook", {})
    menu = [{"command": k, "description": v} for k, v in COMMANDS.items()]
    await loop.run_in_executor(None, bot_call, "setMyCommands", {"commands": menu})
    while True:
        if not BOT_API:
            await asyncio.sleep(10)
            continue
        payload = {"offset": offset, "timeout": 25, "allowed_updates": ["message", "callback_query"]}
        res = await loop.run_in_executor(None, lambda: bot_call("getUpdates", payload, None, 40))
        if not res.get("ok"):
            print(f"[bot updates] {res.get('description')}")
            await asyncio.sleep(5)
            continue
        for u in res.get("result", []):
            offset = u["update_id"] + 1
            if u.get("callback_query"):
                try:
                    await handle_callback(u["callback_query"])
                except Exception:
                    traceback.print_exc()
                continue
            m = u.get("message") or {}
            text = (m.get("text") or "").strip()
            chat = (m.get("chat") or {}).get("id")
            if m.get("from") and (m.get("chat") or {}).get("type") == "private":
                stats_touch(m["from"])
            if chat and m["chat"].get("type") == "private" and ban_until(chat) is not None:
                await loop.run_in_executor(None, bot_send, chat, f"⛔ ты забанен: {ban_text(chat)}")
                continue
            if chat in WAIT and text:
                uid = WAIT.pop(chat)
                if not text.startswith("/"):
                    await loop.run_in_executor(None, bot_call, "sendMessage",
                                               {"chat_id": chat, "text": take_balance(uid, text),
                                                "reply_markup": user_buttons(uid)})
                    continue
            if chat and text.startswith("/start"):
                r = await loop.run_in_executor(None, bot_welcome, chat)
                print(f"[bot] /start from {chat}: {r.get('ok')} {r.get('description', '')}")
            elif chat and text.startswith("/") and m["chat"].get("type") == "private":
                try:
                    await run_command(chat, text[1:].split()[0].split("@")[0].lower() if text[1:] else "help", text)
                except Exception:
                    traceback.print_exc()


async def safe_handle(msg, source):
    try:
        await handle_offer(msg, source)
    except Exception:
        print(f"[handle error] msg={getattr(msg, 'id', '?')}")
        traceback.print_exc()


async def handle_offer(msg, source):
    action = getattr(msg, "action", None)
    if action is None or type(action).__name__ != "MessageActionStarGiftPurchaseOffer":
        return
    if msg.out:
        return
    if getattr(action, "accepted", False) or getattr(action, "declined", False):
        return
    exp = to_ts(getattr(action, "expires_at", None))
    if exp and exp < time.time():
        return
    buyer = getattr(msg.peer_id, "user_id", None)
    if buyer is None:
        return
    dep_id = f"offer{msg.id}u{buyer}"

    if ban_until(buyer) is not None:
        return  # у забаненного звёзды не принимаем

    async with LOCK:
        if dep_id in DONE or time.time() - TRIED.get(dep_id, 0) < 300:
            return
        TRIED[dep_id] = time.time()

        amount = offer_amount(action)
        print(f"[offer/{source}] id={msg.id} from={buyer} amount={amount}")
        if not (MIN_STARS <= amount <= MAX_STARS):
            print(f"[skip] amount {amount} outside {MIN_STARS:g}..{MAX_STARS}")
            return

        try:
            await client(ResolveStarGiftOffer(msg.id, decline=False))
        except Exception as e:
            print(f"[accept fail] {dep_id}: {type(e).__name__}: {e}")
            return

        DONE.add(dep_id)
        jsave(DB_FILE, sorted(DONE))
        stats_deposit(buyer, dep_id, amount)
        print(f"[accepted] {dep_id} amount={amount}")

    try:
        ent = await client.get_entity(buyer)
        if getattr(ent, "bot", False):
            print(f"[notify] sender is a bot, nobody to credit")
            return
    except Exception as e:
        print(f"[entity] {e!r}")
    await notify(buyer, dep_id, amount)


@client.on(events.Raw())
async def on_any(upd):
    if DEBUG:
        print(f"[raw] {type(upd).__name__}")
    if isinstance(upd, types.UpdateNewMessage):
        msg = upd.message
        act = getattr(msg, "action", None)
        if act is not None:
            print(f"[service] {type(act).__name__} out={msg.out}")
        await safe_handle(msg, "live")


async def poll_loop():
    deep = STARTUP_SCAN
    while True:
        try:
            async for d in client.iter_dialogs(limit=30):
                if not d.is_user:
                    continue
                if deep:
                    async for m in client.iter_messages(d.entity, limit=15):
                        await safe_handle(m, "scan")
                    await asyncio.sleep(0.3)
                elif d.unread_count:
                    async for m in client.iter_messages(d.entity, limit=min(d.unread_count, 10)):
                        await safe_handle(m, "poll")
                elif d.message:
                    await safe_handle(d.message, "poll")
            if deep:
                print("[scan] startup scan done")
            deep = False
        except Exception:
            print("[poll error]")
            traceback.print_exc()
        await asyncio.sleep(POLL_SEC)


# ---------- вывод через оффер на NFT ----------
async def tell(chat, text, kb=None):
    payload = {"chat_id": chat, "text": text}
    if kb:
        payload["reply_markup"] = {"inline_keyboard": kb}
    return await asyncio.get_running_loop().run_in_executor(None, bot_call, "sendMessage", payload)


async def admin_tell(text, kb=None):
    return await tell(ADMIN_ID or (await client.get_me()).id, text, kb)


async def wd_fail(wid, uid, amount, why):
    wd_set(wid, status="failed", err=why)
    db("INSERT INTO takes(uid, amount, ts) VALUES(?,?,?)", (uid, -amount, int(time.time())))
    print(f"[withdraw {wid}] fail: {why}")
    await tell(uid, f"вывод {amount} ★ не прошёл: {why}. баланс вернётся при открытии аппа")


async def gift_info(slug):
    res = await client(functions.payments.GetUniqueStarGiftRequest(slug))
    return res.gift, getattr(res.gift.owner_id, "user_id", None), res.users


async def wd_send(wid, uid, slug, amount):
    if ban_until(uid) is not None:
        return await wd_fail(wid, uid, amount, "бан")
    try:
        gift, owner, users = await gift_info(slug)
        user = next((u for u in users if u.id == uid), None)
        if owner != uid or user is None:
            return await wd_fail(wid, uid, amount, "это не твой NFT или он скрыт")
        if gift.offer_min_stars and amount < gift.offer_min_stars:
            return await wd_fail(wid, uid, amount, "на этот NFT нельзя кинуть оффер на такую сумму")
    except Exception as e:
        await admin_tell(f"вывод #{wid}: не смог проверить NFT {slug}: {e!r}")
        return await wd_fail(wid, uid, amount, type(e).__name__)
    wd_set(wid, status="sending", ahash=user.access_hash)
    try:
        upd = await asyncio.wait_for(client(functions.payments.SendStarGiftOfferRequest(
            peer=types.InputPeerUser(uid, user.access_hash), slug=slug,
            price=types.StarsAmount(amount, 0), duration=86400)), 30)
    except errors.RPCError as e:
        await admin_tell(f"вывод #{wid}: оффер не отправлен, {e}")
        return await wd_fail(wid, uid, amount, f"кассир не смог отправить оффер: {e}")
    msg_id = next((u.message.id for u in upd.updates
                   if isinstance(u, types.UpdateNewMessage)
                   and isinstance(getattr(u.message, "action", None), types.MessageActionStarGiftPurchaseOffer)), None)
    if msg_id is None:  # клон может не вернуть сообщение в ответе, ищем в чате
        async for m in client.iter_messages(types.InputPeerUser(uid, user.access_hash), limit=10):
            if m.out and isinstance(getattr(m, "action", None), types.MessageActionStarGiftPurchaseOffer):
                msg_id = m.id
                break
    if msg_id is None:
        raise RuntimeError("нет id оффера")
    wd_set(wid, status="offered", msg_id=msg_id)
    await tell(uid, f"кассир отправил оффер {amount} ★ на {slug}. прими его в чате, NFT вернётся сам")


async def wd_unstick(wid, uid, slug, amount, ahash, err):
    # оффер мог уйти без ответа сервера: сначала ищем его в чате, потом отменяем
    async for m in client.iter_messages(types.InputPeerUser(uid, ahash), limit=20):
        act = getattr(m, "action", None)
        if (m.out and isinstance(act, types.MessageActionStarGiftPurchaseOffer)
                and getattr(act.gift, "slug", None) == slug and act.price.amount == amount
                and not act.declined):
            return wd_set(wid, status="offered", msg_id=m.id, next=0)
    await wd_fail(wid, uid, amount, f"оффер не отправился ({err or 'сервер не ответил'})")


async def wd_check(wid, uid, slug, amount, msg_id, ahash):
    m = await client.get_messages(types.InputPeerUser(uid, ahash), ids=msg_id)
    act = getattr(m, "action", None)
    # клон может не ставить флаг accepted, поэтому смотрим и на владельца NFT
    accepted = getattr(act, "accepted", False)
    if not accepted:
        accepted = (await gift_info(slug))[1] == (await client.get_me()).id
    if accepted:
        print(f"[withdraw {wid}] оффер принят, возвращаю {slug}")
        return wd_set(wid, status="accepted")
    expired = act is not None and to_ts(act.expires_at) + 120 < time.time()
    if act is None or act.declined or expired:
        _, owner, _ = await gift_info(slug)
        if owner == (await client.get_me()).id:
            return wd_set(wid, status="accepted")
        await wd_fail(wid, uid, amount, "оффер отклонён или истёк")


async def gift_refs(slug, uid, ahash):
    """все способы сослаться на подарок: сначала по msg_id (его понимает клон), slug последним"""
    ids, saved, offset = [], [], ""
    try:
        for _ in range(10):
            page = await client(functions.payments.GetSavedStarGiftsRequest(
                peer=types.InputPeerSelf(), offset=offset, limit=100))
            for g in page.gifts:
                if getattr(g.gift, "slug", "").lower() != slug.lower():
                    continue
                print(f"[gifts] найден: msg_id={g.msg_id} saved_id={getattr(g, 'saved_id', None)} "
                      f"transfer_stars={getattr(g, 'transfer_stars', None)} can_transfer_at={getattr(g, 'can_transfer_at', None)}")
                if g.msg_id:
                    ids.append(g.msg_id)
                if getattr(g, "saved_id", None):
                    saved.append(types.InputSavedStarGiftChat(types.InputPeerSelf(), g.saved_id))
            offset = page.next_offset
            if ids or not offset:
                break
    except errors.RPCError as e:
        print(f"[gifts] список подарков: {e}")
    async for m in client.iter_messages(types.InputPeerUser(uid, ahash), limit=20):
        act = getattr(m, "action", None)
        if (isinstance(act, types.MessageActionStarGiftUnique) and not m.out
                and getattr(act.gift, "slug", "").lower() == slug.lower() and m.id not in ids):
            ids.append(m.id)
    print(f"[gifts] {slug}: msg_id {ids or 'не найден'}")
    return [types.InputSavedStarGiftUser(x) for x in ids] + saved + [types.InputSavedStarGiftSlug(slug)]


async def transfer(gift, to):
    """прямая передача, а если отказ, то через платёжную форму (платный трансфер)"""
    try:
        return await client(functions.payments.TransferStarGiftRequest(gift, to))
    except errors.RPCError as e:
        direct = e.message
    try:
        inv = types.InputInvoiceStarGiftTransfer(gift, to)
        form = await client(functions.payments.GetPaymentFormRequest(inv))
        print(f"[transfer] форма получена: {[p.amount for p in form.invoice.prices]} ★")
        return await client(functions.payments.SendStarsFormRequest(form.form_id, inv))
    except errors.RPCError as e:
        raise errors.RPCError(None, f"прямая {direct}, форма {e.message}")


async def wd_return(wid, uid, slug, amount, ahash):
    _, owner, _ = await gift_info(slug)
    if owner != uid:
        to, failed = types.InputPeerUser(uid, ahash), []
        for gift in await gift_refs(slug, uid, ahash):
            try:
                await transfer(gift, to)
                break
            except errors.RPCError as e:
                failed.append(f"{type(gift).__name__}: {e.message}")
        else:
            raise RuntimeError("; ".join(failed))
        await asyncio.sleep(3)
        if (await gift_info(slug))[1] != uid:
            raise RuntimeError("копия ответила успехом, но NFT не у игрока")
    wd_set(wid, status="done", err="")
    add_event(f"wd:{wid}", uid, "withdraw", bet=amount)
    await tell(uid, f"✅ вывод {amount} ★ готов, NFT вернулся к тебе")
    await admin_tell(f"вывод #{wid}: {amount} ★ юзеру {uid}, NFT {slug} возвращён")


async def wd_loop():
    # оборванная отправка: оффер мог уйти, поэтому не повторяем и не возвращаем баланс
    db("UPDATE wd SET status='stuck' WHERE status='sending'")
    db("UPDATE wd SET next=0, warned=0")
    if WITHDRAW_AUTO == "1":
        db("UPDATE wd SET status='new', next=0 WHERE status IN ('ask','wait')")
    for row in db("SELECT id, status, err FROM wd WHERE status NOT IN ('done','failed')"):
        print(f"[withdraw] незавершён #{row[0]}: {row[1]} {row[2]}")
    while True:
        rows = db("SELECT id, uid, slug, amount, status, msg_id, ahash, warned, err FROM wd "
                  "WHERE status IN ('ask','new','offered','accepted','stuck') AND next<=?", (int(time.time()),))
        for wid, uid, slug, amount, status, msg_id, ahash, warned, err in rows:
            try:
                if status == "ask":
                    r = await admin_tell(f"вывод #{wid}: {amount} ★, юзер {uid}, NFT {slug}\n{user_card(uid)}",
                                         [[{"text": "✅ отправить", "callback_data": f"wy:{wid}"},
                                           {"text": "❌ отклонить", "callback_data": f"wn:{wid}"}]])
                    if r.get("ok"):
                        wd_set(wid, status="wait")
                    else:
                        print(f"[withdraw {wid}] админу не доставлено: {r.get('description')} -> нажми Start в боте")
                        wd_set(wid, next=int(time.time()) + 30)
                elif status == "new":
                    await wd_send(wid, uid, slug, amount)
                elif status == "stuck":
                    await wd_unstick(wid, uid, slug, amount, ahash, err)
                elif status == "offered":
                    await wd_check(wid, uid, slug, amount, msg_id, ahash)
                    wd_set(wid, next=int(time.time()) + 10)
                else:
                    await wd_return(wid, uid, slug, amount, ahash)
            except Exception as e:
                traceback.print_exc()
                db("UPDATE wd SET err=? WHERE id=?", (repr(e)[:300], wid))
                if db("SELECT status FROM wd WHERE id=?", (wid,))[0][0] == "sending":
                    wd_set(wid, status="stuck")
                n = TRIES[wid] = TRIES.get(wid, 0) + 1
                wd_set(wid, next=int(time.time()) + min(15 * 2 ** (n - 1), 300))  # 15с, 30с, 1м, 2м, 4м, 5м
                if n >= 3 and not warned:  # разовый сбой не повод дёргать админа
                    wd_set(wid, warned=1)
                    await admin_tell(f"⚠ вывод #{wid} ({status}), {slug}, юзер {uid}: {e!r}. /wd")
        await asyncio.sleep(5)


async def pick_bot_api():
    global BOT_API, BOT_USERNAME
    loop = asyncio.get_running_loop()
    for base in BOT_API_LIST:
        res = await loop.run_in_executor(None, bot_call, "getMe", {}, base)
        print(f"[botapi] {base} -> {res.get('ok')} {res.get('description', '')}")
        if res.get("ok"):
            BOT_API = base
            BOT_USERNAME = res["result"]["username"]
            print(f"[botapi] using {base}, bot @{BOT_USERNAME}")
            return
    print("[botapi] NO working bot api, offers still accepted, link goes from userbot")


async def main():
    known = OFFER_CTOR in tlobjects
    print(f"telethon {telethon.__version__}, offer type known: {known}")
    if not known:
        print("!! this telethon cannot parse gift offers -> pip install -U telethon, offers are dropped silently otherwise")
    await pick_bot_api()
    import_old_users()
    stats_start()
    await client.start(phone=(PHONE or (lambda: input("phone: "))))
    me = await client.get_me()
    print(f"logged in as {me.first_name} ({me.id}), min={MIN_STARS:g}, waiting for offers...")
    asyncio.create_task(pending_loop())
    asyncio.create_task(wd_loop())
    if BOT_API and STATS_URL:
        asyncio.get_running_loop().run_in_executor(None, refresh_buttons)
    asyncio.create_task(poll_loop())
    asyncio.create_task(bot_updates_loop())
    await client.run_until_disconnected()


if __name__ == "__main__":
    asyncio.run(main())
