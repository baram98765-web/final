### 무지개 블록깨기 게임 코드

``` 
#include "raylib.h"
#include <math.h>
#include <stdbool.h>

#define SCREEN_W 800
#define SCREEN_H 600

#define ROWS 7
#define COLS 10

#define BRICK_GAP 4
#define BRICK_TOP_OFFSET 70
#define BRICK_SIDE_MARGIN 20
#define BRICK_HEIGHT 22

typedef struct {
    Rectangle rect;
    Color color;
    bool active;
    int points;
} Brick;

typedef struct {
    Vector2 pos;
    Vector2 vel;
    float radius;
    bool launched;
} Ball;

static Color GetRainbowColor(int row) {
    switch (row % 7) {
        case 0: return (Color){ 235, 50, 50, 255 };   // 빨강
        case 1: return (Color){ 255, 130, 0, 255 };   // 주황
        case 2: return (Color){ 245, 215, 25, 255 };  // 노랑
        case 3: return (Color){ 45, 195, 85, 255 };   // 초록
        case 4: return (Color){ 40, 130, 245, 255 };  // 파랑
        case 5: return (Color){ 55, 55, 165, 255 };   // 남색
        default:return (Color){ 155, 65, 225, 255 };  // 보라
    }
}

static void InitBricks(Brick bricks[ROWS][COLS]) {
    float usableWidth = SCREEN_W - BRICK_SIDE_MARGIN * 2.0f - BRICK_GAP * (COLS - 1);
    float brickWidth = usableWidth / COLS;

    for (int r = 0; r < ROWS; r++) {
        Color rowColor = GetRainbowColor(r);
        int rowPoints = (ROWS - r) * 10; // 위쪽 무지개 줄일수록 높은 점수

        for (int c = 0; c < COLS; c++) {
            bricks[r][c].rect = (Rectangle){
                BRICK_SIDE_MARGIN + c * (brickWidth + BRICK_GAP),
                BRICK_TOP_OFFSET + r * (BRICK_HEIGHT + BRICK_GAP),
                brickWidth,
                BRICK_HEIGHT
            };
            bricks[r][c].color = rowColor;
            bricks[r][c].active = true;
            bricks[r][c].points = rowPoints;
        }
    }
}

static void ResetBallAndPaddle(Rectangle *paddle, Ball *ball) {
    paddle->width = 110.0f;
    paddle->height = 16.0f;
    paddle->x = (SCREEN_W - paddle->width) / 2.0f;
    paddle->y = SCREEN_H - 45.0f;

    ball->radius = 8.0f;
    ball->pos = (Vector2){ paddle->x + paddle->width / 2.0f, paddle->y - ball->radius - 1.0f };
    ball->vel = (Vector2){ 260.0f, -340.0f };
    ball->launched = false;
}

int main(void) {
    InitWindow(SCREEN_W, SCREEN_H, "Rainbow Brick Breaker - raylib");
    SetTargetFPS(60);

    Brick bricks[ROWS][COLS];
    Rectangle paddle;
    Ball ball;

    int score = 0;
    int lives = 3;
    int remainingBricks = ROWS * COLS;
    bool gameOver = false;
    bool victory = false;

    InitBricks(bricks);
    ResetBallAndPaddle(&paddle, &ball);

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();

        // 전체 재시작
        if (IsKeyPressed(KEY_R)) {
            score = 0;
            lives = 3;
            remainingBricks = ROWS * COLS;
            gameOver = false;
            victory = false;
            InitBricks(bricks);
            ResetBallAndPaddle(&paddle, &ball);
        }

        if (!gameOver && !victory) {
            // 1. 패들 이동 (좌/우 방향키 또는 A/D)
            float paddleSpeed = 520.0f;
            if (IsKeyDown(KEY_LEFT) || IsKeyDown(KEY_A)) {
                paddle.x -= paddleSpeed * dt;
            }
            if (IsKeyDown(KEY_RIGHT) || IsKeyDown(KEY_D)) {
                paddle.x += paddleSpeed * dt;
            }

            if (paddle.x < 0.0f) paddle.x = 0.0f;
            if (paddle.x + paddle.width > SCREEN_W) paddle.x = SCREEN_W - paddle.width;

            // 2. 공 발사 대기 상태면 패들 위에 고정
            if (!ball.launched) {
                ball.pos.x = paddle.x + paddle.width / 2.0f;
                ball.pos.y = paddle.y - ball.radius - 1.0f;

                if (IsKeyPressed(KEY_SPACE)) {
                    ball.launched = true;
                }
            } else {
                // 3. 공 이동
                ball.pos.x += ball.vel.x * dt;
                ball.pos.y += ball.vel.y * dt;

                // 좌/우/상단 벽 충돌
                if (ball.pos.x - ball.radius < 0.0f) {
                    ball.pos.x = ball.radius;
                    ball.vel.x *= -1.0f;
                } else if (ball.pos.x + ball.radius > SCREEN_W) {
                    ball.pos.x = SCREEN_W - ball.radius;
                    ball.vel.x *= -1.0f;
                }

                if (ball.pos.y - ball.radius < 45.0f) {
                    ball.pos.y = 45.0f + ball.radius;
                    ball.vel.y *= -1.0f;
                }

                // 바닥으로 떨어짐
                if (ball.pos.y - ball.radius > SCREEN_H) {
                    lives--;
                    if (lives <= 0) {
                        lives = 0;
                        gameOver = true;
                    } else {
                        ResetBallAndPaddle(&paddle, &ball);
                    }
                }

                // 패들 충돌 (맞은 위치에 따라 반사 각도 조절)
                if (ball.vel.y > 0.0f && CheckCollisionCircleRec(ball.pos, ball.radius, paddle)) {
                    float hitPos = (ball.pos.x - (paddle.x + paddle.width / 2.0f)) / (paddle.width / 2.0f);
                    if (hitPos < -1.0f) hitPos = -1.0f;
                    if (hitPos > 1.0f) hitPos = 1.0f;

                    float speed = sqrtf(ball.vel.x * ball.vel.x + ball.vel.y * ball.vel.y);
                    speed = fminf(speed * 1.02f, 680.0f); // 살짝씩 속도 증가

                    float maxBounceAngle = 60.0f * (PI / 180.0f);
                    float angle = hitPos * maxBounceAngle;

                    ball.vel.x = speed * sinf(angle);
                    ball.vel.y = -speed * cosf(angle);
                    ball.pos.y = paddle.y - ball.radius - 1.0f;
                }

                // 무지개 블록 충돌
                bool hitBrickThisFrame = false;
                for (int r = 0; r < ROWS && !hitBrickThisFrame; r++) {
                    for (int c = 0; c < COLS; c++) {
                        if (!bricks[r][c].active) continue;

                        if (CheckCollisionCircleRec(ball.pos, ball.radius, bricks[r][c].rect)) {
                            bricks[r][c].active = false;
                            score += bricks[r][c].points;
                            remainingBricks--;
                            hitBrickThisFrame = true;

                            // 블록의 어느 면에 부딪혔는지 판별해 반사 방향 결정
                            Rectangle br = bricks[r][c].rect;
                            float overlapLeft   = (ball.pos.x + ball.radius) - br.x;
                            float overlapRight  = (br.x + br.width) - (ball.pos.x - ball.radius);
                            float overlapTop    = (ball.pos.y + ball.radius) - br.y;
                            float overlapBottom = (br.y + br.height) - (ball.pos.y - ball.radius);

                            float minOverlapX = fminf(overlapLeft, overlapRight);
                            float minOverlapY = fminf(overlapTop, overlapBottom);

                            if (minOverlapX < minOverlapY) {
                                ball.vel.x *= -1.0f;
                            } else {
                                ball.vel.y *= -1.0f;
                            }

                            if (remainingBricks <= 0) {
                                victory = true;
                            }
                            break;
                        }
                    }
                }
            }
        }

        // 그리기
        BeginDrawing();
        ClearBackground((Color){ 18, 18, 26, 255 });

        // 상단 HUD 바
        DrawRectangle(0, 0, SCREEN_W, 45, (Color){ 30, 30, 42, 255 });
        DrawText(TextFormat("SCORE: %05d", score), 20, 12, 20, RAYWHITE);
        DrawText(TextFormat("LIVES: %d", lives), SCREEN_W - 130, 12, 20, RAYWHITE);

        // 무지개 블록 렌더링
        for (int r = 0; r < ROWS; r++) {
            for (int c = 0; c < COLS; c++) {
                if (!bricks[r][c].active) continue;
                DrawRectangleRec(bricks[r][c].rect, bricks[r][c].color);
                DrawRectangleLinesEx(bricks[r][c].rect, 1.0f, (Color){ 255, 255, 255, 60 });
            }
        }

        // 패들 & 공 렌더링
        DrawRectangleRounded(paddle, 0.4f, 8, RAYWHITE);
        DrawCircleV(ball.pos, ball.radius, GOLD);

        // 안내 / 게임오버 / 승리 메시지
        if (!ball.launched && !gameOver && !victory) {
            const char *msg = "Press SPACE to Launch  |  Move: A/D or Left/Right";
            int textW = MeasureText(msg, 20);
            DrawText(msg, (SCREEN_W - textW) / 2, SCREEN_H / 2 + 40, 20, LIGHTGRAY);
        }

        if (gameOver) {
            DrawRectangle(0, 0, SCREEN_W, SCREEN_H, (Color){ 0, 0, 0, 150 });
            const char *t1 = "GAME OVER";
            const char *t2 = "Press R to Restart";
            DrawText(t1, (SCREEN_W - MeasureText(t1, 48)) / 2, SCREEN_H / 2 - 50, 48, RED);
            DrawText(t2, (SCREEN_W - MeasureText(t2, 24)) / 2, SCREEN_H / 2 + 15, 24, RAYWHITE);
        } else if (victory) {
            DrawRectangle(0, 0, SCREEN_W, SCREEN_H, (Color){ 0, 0, 0, 150 });
            const char *t1 = "RAINBOW CLEAR!";
            const char *t2 = "Press R to Play Again";
            DrawText(t1, (SCREEN_W - MeasureText(t1, 48)) / 2, SCREEN_H / 2 - 50, 48, YELLOW);
            DrawText(t2, (SCREEN_W - MeasureText(t2, 24)) / 2, SCREEN_H / 2 + 15, 24, RAYWHITE);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}

```  
