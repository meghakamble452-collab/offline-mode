# offline-mode

Express software ka **offline-mode master switch**.

Is repo me ek file hai: **`offline`**

## Kya likhna hai

| `offline` file me value | Matlab |
|---|---|
| `true`  | Offline mode **ON** (allowed) — jab VPS down ho, licensed clients (jinke paas valid `Your Id- <id>.inf` hai) chalte rahenge |
| `false` | Offline mode **OFF** — VPS down ho to software bhi ruk jayega (koi bypass nahi) |

> Default = `true`.
> Offline sirf tab chalega jab **VPS sach me down** ho (Cloudflare 523 / timeout). Server chalu hone par hamesha normal online flow hi chalega.

## Kaise badlein (har baar, bina code change)

1. GitHub pe is repo me **`offline`** file kholo.
2. Upar-right pencil (✏️ Edit) dabao.
3. `true` ko `false` karo (ya wapas `true`), **Commit changes** dabao.
4. Bas. ~5 minute me software tak pahunch jata hai (GitHub cache).

**Raw URL (software isko padhta hai):**
`https://raw.githubusercontent.com/meghakamble452-collab/offline-mode/main/offline`
