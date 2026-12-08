`
#include <graphics.h>
#include <conio.h>
#include <stdio.h>
#include <windows.h>

#define WIDTH   640
#define HEIGHT  480
#define ROWS    5
#define COLS    10
#define BRICK_W 56
#define BRICK_H 20
#define GAP     4
#define LEFT_M  22
#define TOP_M   50

#define PADDLE_W 90
#define PADDLE_H 12
#define PADDLE_Y (HEIGHT - 30)
#define BALL_R   7

enum State { READY, PLAYING, WON, LOST };

int   bricks[ROWS][COLS];
float px;
float bx, by, dx, dy;
int   score, lives, bricksLeft;
State state;

int rowColor[ROWS] = { RED, LIGHTRED, YELLOW, GREEN, LIGHTCYAN };

void resetBall() {
    bx = px + PADDLE_W / 2;
    by = PADDLE_Y - BALL_R - 1;
    dx = 3.0f;
    dy = -4.0f;
    state = READY;
}

void initGame() {
    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            bricks[i][j] = 1;
    bricksLeft = ROWS * COLS;
    score = 0;
    lives = 3;
    px = (WIDTH - PADDLE_W) / 2;
    resetBall();
}

void brickRect(int i, int j, int &x1, int &y1, int &x2, int &y2) {
    x1 = LEFT_M + j * (BRICK_W + GAP);
    y1 = TOP_M + i * (BRICK_H + GAP);
    x2 = x1 + BRICK_W;
    y2 = y1 + BRICK_H;
}

void draw() {
    cleardevice();
    char buf[50];

    setcolor(WHITE);
    settextstyle(DEFAULT_FONT, HORIZ_DIR, 1);
    sprintf(buf, "Score: %d", score);
    outtextxy(10, 10, buf);
    sprintf(buf, "Lives: %d", lives);
    outtextxy(WIDTH - 90, 10, buf);
    outtextxy(WIDTH / 2 - 50, 10, "BRICK BREAKER");

    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++)
            if (bricks[i][j]) {
                int x1, y1, x2, y2;
                brickRect(i, j, x1, y1, x2, y2);
                setfillstyle(SOLID_FILL, rowColor[i]);
                bar(x1, y1, x2, y2);
                setcolor(BLACK);
                rectangle(x1, y1, x2, y2);
            }

    setfillstyle(SOLID_FILL, LIGHTBLUE);
    bar((int)px, PADDLE_Y, (int)px + PADDLE_W, PADDLE_Y + PADDLE_H);

    setcolor(WHITE);
    setfillstyle(SOLID_FILL, WHITE);
    fillellipse((int)bx, (int)by, BALL_R, BALL_R);

    setcolor(YELLOW);
    if (state == READY)
        outtextxy(WIDTH / 2 - 100, HEIGHT / 2 + 40, "Press SPACE to launch the ball");
    if (state == WON) {
        settextstyle(DEFAULT_FONT, HORIZ_DIR, 3);
        outtextxy(WIDTH / 2 - 110, HEIGHT / 2, "YOU WIN!");
        settextstyle(DEFAULT_FONT, HORIZ_DIR, 1);
        outtextxy(WIDTH / 2 - 80, HEIGHT / 2 + 40, "Press R to restart");
    }
    if (state == LOST) {
        settextstyle(DEFAULT_FONT, HORIZ_DIR, 3);
        outtextxy(WIDTH / 2 - 130, HEIGHT / 2, "GAME OVER");
        settextstyle(DEFAULT_FONT, HORIZ_DIR, 1);
        outtextxy(WIDTH / 2 - 80, HEIGHT / 2 + 40, "Press R to restart");
    }
}

void update() {
    if (GetAsyncKeyState(VK_LEFT) & 0x8000 || GetAsyncKeyState('A') & 0x8000) px -= 7;
    if (GetAsyncKeyState(VK_RIGHT) & 0x8000 || GetAsyncKeyState('D') & 0x8000) px += 7;
    if (px < 0) px = 0;
    if (px > WIDTH - PADDLE_W) px = WIDTH - PADDLE_W;

    if (state == READY) {
        bx = px + PADDLE_W / 2;
        by = PADDLE_Y - BALL_R - 1;
        if (GetAsyncKeyState(VK_SPACE) & 0x8000) state = PLAYING;
        return;
    }
    if (state != PLAYING) return;

    float oldX = bx, oldY = by;
    bx += dx;
    by += dy;

    if (bx - BALL_R < 0)      { bx = BALL_R;          dx = -dx; }
    if (bx + BALL_R > WIDTH)  { bx = WIDTH - BALL_R;  dx = -dx; }
    if (by - BALL_R < 0)      { by = BALL_R;          dy = -dy; }

    if (dy > 0 && by + BALL_R >= PADDLE_Y && by + BALL_R <= PADDLE_Y + PADDLE_H + 6 &&
        bx >= px && bx <= px + PADDLE_W) {
        float hit = (bx - (px + PADDLE_W / 2)) / (PADDLE_W / 2);
        dx = hit * 5.0f;
        dy = -dy;
        if (dy > 0) dy = -dy;
        by = PADDLE_Y - BALL_R;
    }

    for (int i = 0; i < ROWS; i++)
        for (int j = 0; j < COLS; j++) {
            if (!bricks[i][j]) continue;
            int x1, y1, x2, y2;
            brickRect(i, j, x1, y1, x2, y2);
            if (bx + BALL_R > x1 && bx - BALL_R < x2 &&
                by + BALL_R > y1 && by - BALL_R < y2) {
                bricks[i][j] = 0;
                bricksLeft--;
                score += 10;
                if (oldX + BALL_R <= x1 || oldX - BALL_R >= x2) dx = -dx;
                else dy = -dy;
                if (bricksLeft == 0) state = WON;
                return;
            }
        }

    if (by - BALL_R > HEIGHT) {
        lives--;
        if (lives <= 0) state = LOST;
        else resetBall();
    }
}

int main() {
    initwindow(WIDTH, HEIGHT, "Brick Breaker");
    initGame();

    int page = 0;
    while (true) {
        if (GetAsyncKeyState(VK_ESCAPE) & 0x8000) break;
        if ((state == WON || state == LOST) && (GetAsyncKeyState('R') & 0x8000))
            initGame();

        update();

        setactivepage(page);
        draw();
        setvisualpage(page);
        page = 1 - page;

        delay(16);
    }
    closegraph();
    return 0;
}
`
