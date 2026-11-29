# Meio Shards

## 1.4.2

- The key (or a click) deletes one shard per press, since the game blocks a second delete
  from the same press; the chat line says how many are left ("2 more to go: press again")
  instead of an error
- Auto delete now gets you down to your cap after a /reload or relog
- Meio Bags' "bags full" line names the same shards the key will delete

## 1.4.1

- Settings labels no longer cut short: "Loose shards", "Chat when low"

## 1.4.0

- The Soul Shard counter is no longer on screen: the key, `/shards trim` and data broker
  bars do the work. Want it back? `/shards show on`, or Esc > Options > AddOns > MeioShards
- With the counter gone, the chat line when you run out of shards is now on (`/shards chat
  off` to stop it)

## 1.3.0

- Clicking the counter or pressing the key in combat or a boss fight no longer causes an
  error: it says "not in combat", and you click again after the fight
- `/shards trim` is quiet, so it fits in your Drain Soul macro
- Shows on Titan Panel, ChocolateBar and other data broker bars: count, tooltip, click to
  delete extras, right click for settings
- `/shards help` is shorter and says where to set the delete key
- New, off by default: `/shards auto on` deletes extras by themselves on your next key
  press or click, never in combat or the shards you brought. Not tested in a live game yet,
  so it starts off; tell us how it goes

## 1.2.1

- First release: a Soul Shard counter with a cap, a delete key for the extras and a warning
  when you run low
