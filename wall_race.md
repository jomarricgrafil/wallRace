import os
import sys
from collections import deque

SIZE = 9
WALLS_PER_PLAYER = 5

RESET = "\033[0m"
BOLD = "\033[1m"
DIM = "\033[2m"
RED = "\033[91m"
BLUE = "\033[94m"
YELLOW = "\033[93m"
GREEN = "\033[92m"
PCOLOR = [RED, BLUE]


def enable_ansi():
    if os.name == "nt":
        os.system("")  
def clear():
    sys.stdout.write("\033[H\033[J")


class Quit(Exception):
    pass


class Game:
    def __init__(self, names):
        mid = SIZE // 2
        self.names = names
        self.pos = [(0, mid), (SIZE - 1, mid)]
        self.goal_row = [SIZE - 1, 0]
        self.forward = [1, -1]
        self.walls_left = [WALLS_PER_PLAYER, WALLS_PER_PLAYER]
        self.walls = set()
        self.blocked = set()
        self.turn = 0

    @staticmethod
    def inside(r, c):
        return 0 <= r < SIZE and 0 <= c < SIZE

    def is_blocked(self, a, b):
        return frozenset((a, b)) in self.blocked

    @staticmethod
    def wall_edges(orient, r, c):
        if orient == "h":
            return [frozenset(((r, c), (r + 1, c))),
                    frozenset(((r, c + 1), (r + 1, c + 1)))]
        return [frozenset(((r, c), (r, c + 1))),
                frozenset(((r + 1, c), (r + 1, c + 1)))]

    def destination(self, p, dr, dc):
        r, c = self.pos[p]
        nr, nc = r + dr, c + dc
        if not self.inside(nr, nc) or self.is_blocked((r, c), (nr, nc)):
            return None, "May nakaharang pre."
        if (nr, nc) == self.pos[1 - p]:
            jr, jc = nr + dr, nc + dc
            if self.inside(jr, jc) and not self.is_blocked((nr, nc), (jr, jc)):
                return (jr, jc), None
            return None, "May nakaharang pre."
        return (nr, nc), None
    
    def has_move(self, p):
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            if self.destination(p, dr, dc)[0] is not None:
                return True
        return False
    
    def path_exists(self, p, extra_edges=()):
        blocked = self.blocked | set(extra_edges)
        start = self.pos[p]
        seen = {start}
        q = deque([start])
        while q:
            r, c = q.popleft()
            if r == self.goal_row[p]:
                return True
            for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
                nr, nc = r + dr, c + dc
                if (self.inside(nr, nc) and (nr, nc) not in seen
                        and frozenset(((r, c), (nr, nc))) not in blocked):
                    seen.add((nr, nc))
                    q.append((nr, nc))
        return False

    def can_place(self, orient, r, c):
        if not (0 <= r <= SIZE - 1 and 0 <= c <= SIZE - 1):
            return
        other = "v" if orient == "h" else "h"
        if (orient, r, c) in self.walls:
            return
        if (other, r, c) in self.walls:
            return
        if orient == "h" and (("h", r, c - 1) in self.walls or ("h", r, c + 1) in self.walls):
            return
        if orient == "v" and (("v", r - 1, c) in self.walls or ("v", r + 1, c) in self.walls):
            return
        edges = self.wall_edges(orient, r, c)
        if not (self.path_exists(0, edges) and self.path_exists(1, edges)):
            return 
        return None

    def place_wall(self, p, orient, r, c):
        self.walls.add((orient, r, c))
        self.blocked.update(self.wall_edges(orient, r, c))
        self.walls_left[p] -= 1

    def winner(self):
        for p in (0, 1):
            if self.pos[p][0] == self.goal_row[p]:
                return p
        return None

def render(g, message=""):
    clear()
    letters = [chr(ord("A") + c) for c in range(SIZE)]
    print(f"{BOLD}|||  W A L L   R A C E   ||| :){RESET}")
    print(f"  {RED}{g.names[0]}{RESET} (1) vs {BLUE}{g.names[1]}{RESET} (2)\n")
    print("    " + " ".join(f" {L} " for L in letters))
    for r in range(SIZE):
        row = f" {r + 1:<2} "
        for c in range(SIZE):
            if g.pos[0] == (r, c):
                row += f"{RED}{BOLD}[1]{RESET}"
            elif g.pos[1] == (r, c):
                row += f"{BLUE}{BOLD}[2]{RESET}"
            else:
                row += f"{DIM} . {RESET}"
            if c < SIZE - 1:
                vwall = ("v", r, c) in g.walls or ("v", r - 1, c) in g.walls
                row += f"{YELLOW}║{RESET}" if vwall else " "
        if r == 0:
            row += f"   {BLUE}<- {g.names[1]}'s finish line{RESET}"
        if r == SIZE - 1:
            row += f"   {RED}<- {g.names[0]}'s finish line{RESET}"
        print(row)
        if r < SIZE - 1:
            sep = "    "
            for c in range(SIZE):
                hwall = ("h", r, c) in g.walls or ("h", r, c - 1) in g.walls
                sep += f"{YELLOW}═══{RESET}" if hwall else "   "
                if c < SIZE - 1:
                    if ("h", r, c) in g.walls:
                        sep += f"{YELLOW}═{RESET}"
                    elif ("v", r, c) in g.walls:
                        sep += f"{YELLOW}║{RESET}"
                    else:
                        sep += " "
            print(sep)
    print()
    for p in (0, 1):
        marker = "▶" if g.turn == p else " "
        print(f" {marker} {PCOLOR[p]}{g.names[p]}{RESET}: walls left {g.walls_left[p]}"
              f"   (forward = {'DOWN' if g.forward[p] == 1 else 'UP'} the screen)")
    print()
    if message:
        print(f" {message}\n")


HELP = f"""
{BOLD}PAANO GA ARE?{RESET}
Salitan kayo pre. Pili ka na laang ba ga kung gagalaw ka o haharangan mo siya gamit yung walls. 
MAHULI SAPOK!

  w - forward (abante)
  s - backward (atras)
  a - left (kaliwa)
  d - right (kanan)
  h E4 - horizontal wall (pahiga)
  v E4 - vertical wall (patayo)
  help - guide mo sa rules pre
"""

MOVES = {
    "w": "forward",
    "s": "back",
    "a": "left",
    "d": "right",
}


def parse_cell(text):
    text = text.strip().upper()
    if len(text) < 2 or not text[0].isalpha() or not text[1:].isdigit():
        return None
    c = ord(text[0]) - ord("A")
    r = int(text[1:]) - 1
    if not (0 <= r < SIZE and 0 <= c < SIZE):
        return None
    return r, c


def take_turn(g, raw):
    parts = raw.strip().lower().split()
    if not parts:
        return False, ""
    cmd = parts[0]
    p = g.turn

    if cmd in ("quit", "exit", "q"):
        raise Quit
    if cmd in ("help", "?"):
        input(HELP + "\n Press Enter to continue...")
        return False, ""

    if cmd in MOVES:
        d = MOVES[cmd]
        dr, dc = {
            "forward": (g.forward[p], 0),
            "back": (-g.forward[p], 0),
            "left": (0, -1),
            "right": (0, 1),
        }[d]
        dest, err = g.destination(p, dr, dc)
        if dest is None:
            return False, err
        jumped = abs(dest[0] - g.pos[p][0]) + abs(dest[1] - g.pos[p][1]) == 2
        g.pos[p] = dest
        return True, f"{g.names[p]} {'jumped' if jumped else 'moved'} {d}."

    if cmd in ("h", "v"):
        if len(parts) != 2:
            return False, "Usage: h E4   or   v E4"
        cell = parse_cell(parts[1])
        if cell is None:
            return False, f"'{parts[1]}' isn't a valid cell (use a letter A-{chr(64 + SIZE)} and number 1-{SIZE})."
        if g.walls_left[p] == 0:
            return False, "Ubos na walls mo boi. Sumugod ka na lang!"
        err = g.can_place(cmd, *cell)
        if err:
            return False, err
        g.place_wall(p, cmd, *cell)
        kind = "horizontal" if cmd == "h" else "vertical"
        return True, f"{g.names[p]} placed a {kind} wall at {parts[1].upper()}."

    return False, f"Unknown command '{raw.strip()}'. Type 'help' for the rules."


def play(names):
    g = Game(names)
    message = "G na! Type mo 'help' pre para sa rules."
    while True:
        # nobody can move and no walls -> skip the turn
        if not g.has_move(g.turn) and g.walls_left[g.turn] == 0:
            message = f"{g.names[g.turn]} has no legal moves and no walls - turn skipped."
            g.turn = 1 - g.turn
            continue

        render(g, message)
        p = g.turn
        try:
            raw = input(f" {PCOLOR[p]}{g.names[p]}{RESET} > ")
        except EOFError:
            raise Quit
        used, msg = take_turn(g, raw)
        message = msg
        if not used:
            if msg:
                message = f"{RED}{msg}{RESET}"
            continue

        w = g.winner()
        if w is not None:
            render(g, message)
            print(f" {GREEN}{BOLD}*** {g.names[w]} WINS! Bawi ka na lang lodicakes :) ***{RESET}\n")
            return
        g.turn = 1 - g.turn


def main():
    enable_ansi()
    clear()
    print(f"{BOLD}|||  W A L L  R A C E  |||{RESET}\n")
    print(HELP)
    try:
        n1 = input(" Pangalan mo ssob? (Enter for 'Player 1'): ").strip() or "Player 1"
        n2 = input(" Pangalan mo ssob? (Enter for 'Player 2'): ").strip() or "Player 2"
        while True:
            play([n1, n2])
            again = input(" Iisa ka pa? (gew/nyek): ").strip().lower()
            if again not in ("gew"):
                break
    except (Quit, KeyboardInterrupt):
        pass
    print("\n Matsalab sa paglaro! mwa mwa xoxo :)")


if __name__ == "__main__":
    main()
