# DIALPOL release notes

> Polarize: Reversi for The Major BBS v10
>
> Polarize (1997 to 1999) by PSI. This version by Marc (Dialsoft) and
> Claude (Anthropic AI).

Newest first. Each `## vX.Y.Z` section is shipped in the package as
DIALPOL\DIALPOL.RLN.

## v3.0.2 (2026-12-26) All games come back

> Fixes games missing after the BBS was started again

- After a restart of the BBS, only one game and one player were loaded; the
  others stayed on disk but were not shown. All of them load now. Games
  hidden by 3.0.1 come back, except where a new game had taken the number.

## v3.0.1 (2026-12-26) Back on the board

> PSI's Polarize 2.00, written new for The Major BBS v10

The game
- Reversi for two callers. Games are kept, so a game can last days: make
  one move, log off, and come back when the other has moved.
- Ratings, several games at once, watching the games of others, talk and
  whispers, as in 1997. The commands of 1997 still work.
- New: a computer player with three levels. Its games don't change
  ratings.

New screens
- A games screen with your games, open games and all games. Keys act at
  once; the arrow keys choose.
- The board is always in view. Move a cursor with the arrow keys and press
  Enter, or type the square, for example A3.
- Dots mark the squares you can play, chips turn over one after the other,
  and the last move is marked. HINTS and BEEP turn dots and beep off.
- Four pages of help and a list of ratings.
- Only what changes is sent, so it also plays well on slow lines.

What works differently from 1997
- It says at logon in which games it is your turn, and tells you while you
  are elsewhere on the BBS.
- Who gives up or doesn't move in time loses. The other player adds their
  own chips to their rating.
- Only the nightly cleanup counts days, and only once a day, also when the
  cleanup runs twice.
- When an account is deleted, the other players win its games.
- The ad at logon is off until you turn it on.
- Games and ratings of the 1997 version can't be used; everybody starts
  new.

For the sysop
- 18 settings on a setup page inside the game (S on the games screen).
  Changes work at once, also for people who play.
- D on the games screen deletes a game.
- No activation code, no trial period.

Safety
- Every setting and every saved game is checked when it is loaded. A
  damaged game is left out and named in the audit trail; the others go on.
- A move is on disk before the other player sees it. A dropped line or a
  restart of the BBS loses nothing.
