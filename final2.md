# 테트리스 게임 코드

```
#include "raylib.h"
#include <stdbool.h>
#include <stdlib.h>
#include <time.h>

#define BOARD_COLS 10
#define BOARD_ROWS 20
#define CELL_SIZE 30

#define BOARD_X 40
#define BOARD_Y 60

#define SCREEN_W 540
#define SCREEN_H 690

typedef struct {
    int type;      // 0~6: I, O, T, S, Z, J, L
    int rotation;  // 0~3
    int x;         // 보드 기준 열 위치
    int y;         // 보드 기준 행 위치
} Piece;

// 7가지 테트로미노의 4가지 회전 상태 (4x4 그리드)
static const int SHAPES[7][4][4][4] = {
    // 0: I (청록)
    {
        {
            {0,0,0,0},
            {1,1,1,1},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,0,1,0},
            {0,0,1,0},
            {0,0,1,0},
            {0,0,1,0}
        },
        {
            {0,0,0,0},
            {0,0,0,0},
            {1,1,1,1},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,1,0,0}
        }
    },
    // 1: O (노랑)
    {
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        }
    },
    // 2: T (보라)
    {
        {
            {0,1,0,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {1,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    },
    // 3: S (초록)
    {
        {
            {0,1,1,0},
            {1,1,0,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,1,0},
            {0,0,1,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {0,1,1,0},
            {1,1,0,0},
            {0,0,0,0}
        },
        {
            {1,0,0,0},
            {1,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    },
    // 4: Z (빨강)
    {
        {
            {1,1,0,0},
            {0,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,0,1,0},
            {0,1,1,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,0,0},
            {0,1,1,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {1,1,0,0},
            {1,0,0,0},
            {0,0,0,0}
        }
    },
    // 5: J (파랑)
    {
        {
            {1,0,0,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,1,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {0,0,1,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {1,1,0,0},
            {0,0,0,0}
        }
    },
    // 6: L (주황)
    {
        {
            {0,0,1,0},
            {1,1,1,0},
            {0,0,0,0},
            {0,0,0,0}
        },
        {
            {0,1,0,0},
            {0,1,0,0},
            {0,1,1,0},
            {0,0,0,0}
        },
        {
            {0,0,0,0},
            {1,1,1,0},
            {1,0,0,0},
            {0,0,0,0}
        },
        {
            {1,1,0,0},
            {0,1,0,0},
            {0,1,0,0},
            {0,0,0,0}
        }
    }
};

static Color GetPieceColor(int type) {
    switch (type) {
        case 0: return (Color){ 0, 220, 220, 255 };   // I: 청록
        case 1: return (Color){ 245, 210, 30, 255 };   // O: 노랑
        case 2: return (Color){ 165, 75, 225, 255 };  // T: 보라
        case 3: return (Color){ 65, 205, 95, 255 };   // S: 초록
        case 4: return (Color){ 235, 60, 65, 255 };   // Z: 빨강
        case 5: return (Color){ 55, 125, 245, 255 };  // J: 파랑
        case 6: return (Color){ 245, 135, 35, 255 };  // L: 주황
        default: return RAYWHITE;
    }
}

// 보드: -1은 빈 칸, 0~6은 해당 블록 색상 인덱스
static void ClearBoard(int board[BOARD_ROWS][BOARD_COLS]) {
    for (int r = 0; r < BOARD_ROWS; r++) {
        for (int c = 0; c < BOARD_COLS; c++) {
            board[r][c] = -1;
        }
    }
}

static bool CanPlacePiece(const int board[BOARD_ROWS][BOARD_COLS], Piece p) {
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (SHAPES[p.type][p.rotation][r][c] == 0) continue;

            int bx = p.x + c;
            int by = p.y + r;

            if (bx < 0 || bx >= BOARD_COLS || by >= BOARD_ROWS) {
                return false;
            }
            if (by >= 0 && board[by][bx] != -1) {
                return false;
            }
        }
    }
    return true;
}

static void LockPiece(int board[BOARD_ROWS][BOARD_COLS], Piece p) {
    for (int r = 0; r < 4; r++) {
        for (int c = 0; c < 4; c++) {
            if (SHAPES[p.type][p.rotation][r][c] == 0) continue;

            int bx = p.x + c;
            int by = p.y + r;
            if (by >= 0 && by < BOARD_ROWS && bx >= 0 && bx < BOARD_COLS) {
                board[by][bx] = p.type;
            }
        }
    }
}

static int ClearLines(int board[BOARD_ROWS][BOARD_COLS]) {
    int linesCleared = 0;

    for (int r = BOARD_ROWS - 1; r >= 0; r--) {
        bool full = true;
        for (int c = 0; c < BOARD_COLS; c++) {
            if (board[r][c] == -1) {
                full = false;
                break;
            }
        }

        if (full) {
            linesCleared++;
            for (int row = r; row > 0; row--) {
                for (int col = 0; col < BOARD_COLS; col++) {
                    board[row][col] = board[row - 1][col];
                }
            }
            for (int col = 0; col < BOARD_COLS; col++) {
                board[0][col] = -1;
            }
            r++; // 내려온 줄도 다시 검사
        }
    }

    return linesCleared;
}

static Piece SpawnPiece(int type) {
    Piece p;
    p.type = type;
    p.rotation = 0;
    p.x = BOARD_COLS / 2 - 2;
    p.y = -1;
    return p;
}

static void DrawBlockCell(int px, int py, int size, Color color) {
    Rectangle rec = { (float)px, (float)py, (float)size, (float)size };
    DrawRectangleRec(rec, color);
    DrawRectangleLinesEx(rec, 1.5f, (Color){ 255, 255, 255, 70 });
}

int main(void) {
    InitWindow(SCREEN_W, SCREEN_H, "Tetris - raylib");
    SetTargetFPS(60);
    srand((unsigned int)time(NULL));

    int board[BOARD_ROWS][BOARD_COLS];
    ClearBoard(board);

    Piece current = SpawnPiece(rand() % 7);
    Piece next = SpawnPiece(rand() % 7);

    int score = 0;
    int lines = 0;
    float fallTimer = 0.0f;
    bool gameOver = false;

    while (!WindowShouldClose()) {
        float dt = GetFrameTime();

        if (IsKeyPressed(KEY_R)) {
            ClearBoard(board);
            current = SpawnPiece(rand() % 7);
            next = SpawnPiece(rand() % 7);
            score = 0;
            lines = 0;
            fallTimer = 0.0f;
            gameOver = false;
        }

        if (!gameOver) {
            // 좌우 이동
            if (IsKeyPressed(KEY_LEFT) || IsKeyPressed(KEY_A)) {
                Piece moved = current;
                moved.x -= 1;
                if (CanPlacePiece(board, moved)) current = moved;
            }
            if (IsKeyPressed(KEY_RIGHT) || IsKeyPressed(KEY_D)) {
                Piece moved = current;
                moved.x += 1;
                if (CanPlacePiece(board, moved)) current = moved;
            }

            // 회전 (벽/블록에 걸리면 좌우 1칸씩 보정 시도)
            if (IsKeyPressed(KEY_UP) || IsKeyPressed(KEY_W)) {
                Piece rotated = current;
                rotated.rotation = (current.rotation + 1) % 4;
                if (CanPlacePiece(board, rotated)) {
                    current = rotated;
                } else {
                    rotated.x = current.x - 1;
                    if (CanPlacePiece(board, rotated)) {
                        current = rotated;
                    } else {
                        rotated.x = current.x + 1;
                        if (CanPlacePiece(board, rotated)) {
                            current = rotated;
                        }
                    }
                }
            }

            // 하드 드롭 (Space)
            if (IsKeyPressed(KEY_SPACE)) {
                while (true) {
                    Piece nextPos = current;
                    nextPos.y += 1;
                    if (CanPlacePiece(board, nextPos)) {
                        current = nextPos;
                        score += 2;
                    } else {
                        break;
                    }
                }
                LockPiece(board, current);
                int cleared = ClearLines(board);
                if (cleared > 0) {
                    lines += cleared;
                    score += cleared * cleared * 100;
                }
                current = next;
                next = SpawnPiece(rand() % 7);
                fallTimer = 0.0f;
                if (!CanPlacePiece(board, current)) {
                    gameOver = true;
                }
            }

            // 낙하 속도 (소프트 드롭 시 빨라짐)
            bool softDrop = IsKeyDown(KEY_DOWN) || IsKeyDown(KEY_S);
            float fallInterval = softDrop ? 0.06f : 0.65f;
            fallTimer += dt;

            if (fallTimer >= fallInterval) {
                fallTimer = 0.0f;
                Piece down = current;
                down.y += 1;

                if (CanPlacePiece(board, down)) {
                    current = down;
                    if (softDrop) score += 1;
                } else {
                    LockPiece(board, current);
                    int cleared = ClearLines(board);
                    if (cleared > 0) {
                        lines += cleared;
                        score += cleared * cleared * 100;
                    }
                    current = next;
                    next = SpawnPiece(rand() % 7);
                    if (!CanPlacePiece(board, current)) {
                        gameOver = true;
                    }
                }
            }
        }

        // 화면 그리기
        BeginDrawing();
        ClearBackground((Color){ 18, 20, 28, 255 });

        DrawText("TETRIS", BOARD_X, 18, 28, RAYWHITE);

        // 보드 배경 및 격자
        int boardW = BOARD_COLS * CELL_SIZE;
        int boardH = BOARD_ROWS * CELL_SIZE;
        DrawRectangle(BOARD_X, BOARD_Y, boardW, boardH, (Color){ 28, 31, 42, 255 });

        for (int r = 0; r < BOARD_ROWS; r++) {
            for (int c = 0; c < BOARD_COLS; c++) {
                int x = BOARD_X + c * CELL_SIZE;
                int y = BOARD_Y + r * CELL_SIZE;
                DrawRectangleLines(x, y, CELL_SIZE, CELL_SIZE, (Color){ 42, 46, 62, 255 });

                if (board[r][c] != -1) {
                    DrawBlockCell(x, y, CELL_SIZE, GetPieceColor(board[r][c]));
                }
            }
        }

        // 현재 떨어지는 블록 그리기
        if (!gameOver) {
            Color cColor = GetPieceColor(current.type);
            for (int r = 0; r < 4; r++) {
                for (int c = 0; c < 4; c++) {
                    if (SHAPES[current.type][current.rotation][r][c] == 1) {
                        int bx = current.x + c;
                        int by = current.y + r;
                        if (by >= 0) {
                            DrawBlockCell(BOARD_X + bx * CELL_SIZE, BOARD_Y + by * CELL_SIZE, CELL_SIZE, cColor);
                        }
                    }
                }
            }
        }

        DrawRectangleLines(BOARD_X, BOARD_Y, boardW, boardH, LIGHTGRAY);

        // 우측 패널 (NEXT / SCORE / LINES / 조작법)
        int panelX = BOARD_X + boardW + 25;
        DrawText("NEXT", panelX, BOARD_Y + 10, 20, LIGHTGRAY);
        DrawRectangle(panelX, BOARD_Y + 40, 120, 120, (Color){ 28, 31, 42, 255 });
        DrawRectangleLines(panelX, BOARD_Y + 40, 120, 120, DARKGRAY);

        Color nColor = GetPieceColor(next.type);
        for (int r = 0; r < 4; r++) {
            for (int c = 0; c < 4; c++) {
                if (SHAPES[next.type][0][r][c] == 1) {
                    DrawBlockCell(panelX + 12 + c * 24, BOARD_Y + 52 + r * 24, 24, nColor);
                }
            }
        }

        DrawText("SCORE", panelX, BOARD_Y + 190, 20, LIGHTGRAY);
        DrawText(TextFormat("%d", score), panelX, BOARD_Y + 218, 26, GOLD);

        DrawText("LINES", panelX, BOARD_Y + 270, 20, LIGHTGRAY);
        DrawText(TextFormat("%d", lines), panelX, BOARD_Y + 298, 26, SKYBLUE);

        DrawText("CONTROLS", panelX, BOARD_Y + 370, 18, LIGHTGRAY);
        DrawText("A/D or L/R: Move", panelX, BOARD_Y + 398, 15, GRAY);
        DrawText("W or UP: Rotate", panelX, BOARD_Y + 420, 15, GRAY);
        DrawText("S or DOWN: Soft Drop", panelX, BOARD_Y + 442, 15, GRAY);
        DrawText("SPACE: Hard Drop", panelX, BOARD_Y + 464, 15, GRAY);
        DrawText("R: Restart", panelX, BOARD_Y + 486, 15, GRAY);

        if (gameOver) {
            DrawRectangle(BOARD_X, BOARD_Y, boardW, boardH, (Color){ 0, 0, 0, 175 });
            const char *g1 = "GAME OVER";
            const char *g2 = "Press R";
            DrawText(g1, BOARD_X + (boardW - MeasureText(g1, 32)) / 2, BOARD_Y + boardH / 2 - 30, 32, RED);
            DrawText(g2, BOARD_X + (boardW - MeasureText(g2, 20)) / 2, BOARD_Y + boardH / 2 + 12, 20, RAYWHITE);
        }

        EndDrawing();
    }

    CloseWindow();
    return 0;
}
``` 
