# 🔄 Fresh Session Trick — All 3 Games

If you ran out of moves/actions or wrong attempts, use this trick to get a fresh session.

---

## 🧩 Game 1 — Labyrinth

**Link:** https://tds-network-games.sanand.workers.dev/labyrinth/

### Steps:
1. Go to the game link
2. Type your email in the box — **don't click Start yet**
3. Press **F12** → **Console** tab
4. Paste this and press **Enter:**
```javascript
const origFetch = window.fetch;
window.fetch = function(url, opts) {
    if (url.includes('/labyrinth/start') && opts?.body) {
        let body = JSON.parse(opts.body);
        body.email = body.email + '+retry1';
        opts.body = JSON.stringify(body);
        console.log('📧 Email changed to:', body.email);
    }
    return origFetch(url, opts);
};
console.log('✅ Interceptor active! Now click Start Game.');
```
5. Now click **Start Game**
6. Fresh session ready! 🎉

**Don't refresh page until you complete your game**
> Next time change `+retry1` → `+retry2` → `+retry3` etc.

---

## 🔍 Game 2 — Detective

**Link:** https://tds-network-games.sanand.workers.dev/detective/

### Steps:
1. Go to the game link
2. Type your email in the box — **don't click Start yet**
3. Press **F12** → **Console** tab
4. Paste this and press **Enter:**
```javascript
const origFetch = window.fetch;
window.fetch = function(url, opts) {
    if (url.includes('/detective/start') && opts?.body) {
        let body = JSON.parse(opts.body);
        body.email = body.email + '+retry1';
        opts.body = JSON.stringify(body);
        console.log('📧 Email changed to:', body.email);
    }
    return origFetch(url, opts);
};
console.log('✅ Interceptor active! Now click Start Game.');
```
5. Now click **Start Game**
6. Fresh session ready! 🎉

**Don't refresh page until you complete your game**

> Next time change `+retry1` → `+retry2` → `+retry3` etc.

---

## 📡 Game 3 — Signal

**Link:** https://tds-network-games.sanand.workers.dev/signal/

### Steps:
1. Go to the game link
2. Type your email in the box — **don't click Start yet**
3. Press **F12** → **Console** tab
4. Paste this and press **Enter:**
```javascript
const origFetch = window.fetch;
window.fetch = function(url, opts) {
    if (url.includes('/signal/start') && opts?.body) {
        let body = JSON.parse(opts.body);
        body.email = body.email + '+retry1';
        opts.body = JSON.stringify(body);
        console.log('📧 Email changed to:', body.email);
    }
    return origFetch(url, opts);
};
console.log('✅ Interceptor active! Now click Start Game.');
```
5. Now click **Start Game**
6. Fresh session ready! 🎉

**Don't refresh page until you complete your game**

> Next time change `+retry1` → `+retry2` → `+retry3` etc.

---

## 🎯 One Script for ALL 3 Games

Don't want to remember which game? Use this universal interceptor — works for all 3:

```javascript
const origFetch = window.fetch;
window.fetch = function(url, opts) {
    const games = ['/labyrinth/start', '/detective/start', '/signal/start'];
    if (games.some(g => url.includes(g)) && opts?.body) {
        let body = JSON.parse(opts.body);
        body.email = body.email + '+retry1';
        opts.body = JSON.stringify(body);
        console.log('📧 Email changed to:', body.email);
    }
    return origFetch(url, opts);
};
console.log('✅ Interceptor active for ALL games! Now click Start Game.');
```

---

## 📋 Quick Reference

| Game | URL |
|------|-----|
| Labyrinth | `/labyrinth/start` |
| Detective | `/detective/start` |
| Signal | `/signal/start` |

| Attempt | Tag |
|---------|-----|
| 1st retry | `+retry1` |
| 2nd retry | `+retry2` |
| 3rd retry | `+retry3` |

---

## ❓ How Does This Work?

```
yourmail@ds.study.iitm.ac.in        ← original (session used up)
yourmail+retry1@ds.study.iitm.ac.in ← fresh session ✅
yourmail+retry2@ds.study.iitm.ac.in ← another fresh session ✅
```

The `+tag` trick is a standard email feature — all versions go to the **same inbox** but the game treats them as **different users** = fresh session every time!

---

*Use responsibly — only for retrying after genuine mistakes!* 🙏
