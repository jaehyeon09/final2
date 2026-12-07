```
#include "raylib.h"
#include <stdlib.h>
#include <time.h>
#include <stdbool.h>

#define SCREEN_WIDTH 800
#define SCREEN_HEIGHT 600

#define COLS 10
#define ROWS 20
#define CELL_SIZE 25

// 블록 종류
#define BLOCK_COUNT 7

// 블록 구조체
typedef struct
{
    int type;
    int rotation;
    int x;
    int y;
} Piece;

// 게임 변수
int board[ROWS][COLS];

int score = 0;
int lives = 3;

bool gameOver = false;

// 현재 블록과 다음 블록
Piece currentPiece;
int nextPiece;
int nextNextPiece;

// 공통 색상 배열
Color blockColors[BLOCK_COUNT] =
{
    { 0, 255, 255, 255 },   // I - 하늘색
    { 255, 255, 0, 255 },   // O - 노란색
    { 160, 32, 240, 255 },  // T - 보라색
    { 0, 200, 0, 255 },     // S - 초록색
    { 255, 0, 0, 255 },     // Z - 빨간색
    { 0, 0, 255, 255 },     // J - 파란색
    { 255, 165, 0, 255 }    // L - 주황색
};

// 7가지 테트리스 블록 모양
int shapes[BLOCK_COUNT][4][4] =
{
    // I
    {
        {0,0,0,0},
        {1,1,1,1},
        {0,0,0,0},
        {0,0,0,0}
    },

    // O
    {
        {0,1,1,0},
        {0,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },

    // T
    {
        {0,1,0,0},
        {1,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },

    // S
    {
        {0,1,1,0},
        {1,1,0,0},
        {0,0,0,0},
        {0,0,0,0}
    },

    // Z
    {
        {1,1,0,0},
        {0,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },

    // J
    {
        {1,0,0,0},
        {1,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    },

    // L
    {
        {0,0,1,0},
        {1,1,1,0},
        {0,0,0,0},
        {0,0,0,0}
    }
};

// 블록 모양 가져오기
int GetBlockCell(int type, int rotation, int row, int col)
{
    int r = row;
    int c = col;

    for (int i = 0; i < rotation; i++)
    {
        int temp = r;
        r = 3 - c;
        c = temp;
    }

    return shapes[type][r][c];
}

// 보드 초기화
void ClearBoard(void)
{
    for (int r = 0; r < ROWS; r++)
    {
        for (int c = 0; c < COLS; c++)
        {
            board[r][c] = -1;
        }
    }
}

// 블록 충돌 검사
bool CheckCollision(Piece piece)
{
    for (int r = 0; r < 4; r++)
    {
        for (int c = 0; c < 4; c++)
        {
            if (GetBlockCell(
                piece.type,
                piece.rotation,
                r,
                c))
            {
                int x = piece.x + c;
                int y = piece.y + r;

                // 좌우 벽 충돌
                if (x < 0 || x >= COLS)
                {
                    return true;
                }

                // 바닥 충돌
                if (y >= ROWS)
                {
                    return true;
                }

                // 보드 위쪽은 허용
                if (y >= 0 && board[y][x] != -1)
                {
                    return true;
                }
            }
        }
    }

    return false;
}

// 블록 생성
void SpawnPiece(void)
{
    currentPiece.type = nextPiece;
    currentPiece.rotation = 0;
    currentPiece.x = 3;
    currentPiece.y = 0;

    // 다음 블록 순서 변경
    nextPiece = nextNextPiece;
    nextNextPiece = GetRandomValue(0, BLOCK_COUNT - 1);

    // 새 블록이 생성되지 못하면 생명 감소
    if (CheckCollision(currentPiece))
    {
        lives--;

        if (lives <= 0)
        {
            gameOver = true;
        }
        else
        {
            // 생명이 남아 있으면 보드 초기화
            ClearBoard();

            currentPiece.x = 3;
            currentPiece.y = 0;
        }
    }
}

// 게임 초기화
void ResetGame(void)
{
    ClearBoard();

    score = 0;
    lives = 3;
    gameOver = false;

    nextPiece = GetRandomValue(0, BLOCK_COUNT - 1);
    nextNextPiece = GetRandomValue(0, BLOCK_COUNT - 1);

    SpawnPiece();
}

// 블록 고정
void LockPiece(void)
{
    bool topOut = false;

    for (int r = 0; r < 4; r++)
    {
        for (int c = 0; c < 4; c++)
        {
            if (GetBlockCell(
                currentPiece.type,
                currentPiece.rotation,
                r,
                c))
            {
                int x = currentPiece.x + c;
                int y = currentPiece.y + r;

                if (y < 0)
                {
                    topOut = true;
                }
                else if (y < ROWS && x >= 0 && x < COLS)
                {
                    board[y][x] = currentPiece.type;
                }
            }
        }
    }

    // 블록이 보드 위쪽을 넘어가면 생명 감소
    if (topOut)
    {
        lives--;

        if (lives <= 0)
        {
            gameOver = true;
        }
        else
        {
            ClearBoard();
        }
    }
    else
    {
        // 완성된 줄 삭제
        int linesCleared = 0;

        for (int r = ROWS - 1; r >= 0; r--)
        {
            bool full = true;

            for (int c = 0; c < COLS; c++)
            {
                if (board[r][c] == -1)
                {
                    full = false;
                    break;
                }
            }

            if (full)
            {
                linesCleared++;

                // 위쪽 줄을 아래로 이동
                for (int y = r; y > 0; y--)
                {
                    for (int x = 0; x < COLS; x++)
                    {
                        board[y][x] = board[y - 1][x];
                    }
                }

                // 맨 위 줄 비우기
                for (int x = 0; x < COLS; x++)
                {
                    board[0][x] = -1;
                }

                // 같은 행을 다시 검사
                r++;
            }
        }

        // 점수 계산
        if (linesCleared == 1) score += 100;
        if (linesCleared == 2) score += 300;
        if (linesCleared == 3) score += 500;
        if (linesCleared == 4) score += 800;
    }

    // 다음 블록 생성
    if (!gameOver)
    {
        SpawnPiece();
    }
}

// 블록 그리기
void DrawPiece(Piece piece, int offsetX, int offsetY)
{
    for (int r = 0; r < 4; r++)
    {
        for (int c = 0; c < 4; c++)
        {
            if (GetBlockCell(
                piece.type,
                piece.rotation,
                r,
                c))
            {
                int x = offsetX + (piece.x + c) * CELL_SIZE;
                int y = offsetY + (piece.y + r) * CELL_SIZE;

                DrawRectangle(
                    x, y,
                    CELL_SIZE,
                    CELL_SIZE,
                    blockColors[piece.type]
                );

                DrawRectangleLines(
                    x, y,
                    CELL_SIZE,
                    CELL_SIZE,
                    WHITE
                );
            }
        }
    }
}

// 미리 보기 블록 그리기
void DrawPreview(int type, int x, int y)
{
    for (int r = 0; r < 4; r++)
    {
        for (int c = 0; c < 4; c++)
        {
            if (shapes[type][r][c])
            {
                DrawRectangle(
                    x + c * 18,
                    y + r * 18,
                    18,
                    18,
                    blockColors[type]
                );

                DrawRectangleLines(
                    x + c * 18,
                    y + r * 18,
                    18,
                    18,
                    WHITE
                );
            }
        }
    }
}

// 게임 보드 그리기
void DrawBoard(void)
{
    int boardX = 250;
    int boardY = 50;

    for (int r = 0; r < ROWS; r++)
    {
        for (int c = 0; c < COLS; c++)
        {
            int x = boardX + c * CELL_SIZE;
            int y = boardY + r * CELL_SIZE;

            if (board[r][c] != -1)
            {
                DrawRectangle(
                    x, y,
                    CELL_SIZE,
                    CELL_SIZE,
                    blockColors[board[r][c]]
                );

                DrawRectangleLines(
                    x, y,
                    CELL_SIZE,
                    CELL_SIZE,
                    WHITE
                );
            }
            else
            {
                DrawRectangleLines(
                    x, y,
                    CELL_SIZE,
                    CELL_SIZE,
                    DARKGRAY
                );
            }
        }
    }

    // 현재 블록
    DrawPiece(currentPiece, boardX, boardY);
}

// 정보 화면
void DrawInformation(void)
{
    DrawText("SCORE", 540, 60, 25, WHITE);

    DrawText(
        TextFormat("%d", score),
        540, 95, 30, YELLOW
    );

    DrawText("LIFE", 540, 155, 25, WHITE);

    // 생명 표시
    for (int i = 0; i < lives; i++)
    {
        DrawText(
            "*",
            540 + i * 30,
            190,
            30,
            RED
        );
    }

    DrawText("NEXT", 540, 250, 20, WHITE);

    DrawPreview(nextPiece, 550, 285);

    DrawText("NEXT NEXT", 540, 375, 20, WHITE);

    DrawPreview(nextNextPiece, 550, 410);

    DrawText("LEFT / RIGHT : MOVE", 520, 500, 15, LIGHTGRAY);
    DrawText("UP : ROTATE", 520, 525, 15, LIGHTGRAY);
    DrawText("DOWN : DROP", 520, 550, 15, LIGHTGRAY);
}

// 게임 오버 화면
void DrawGameOver(void)
{
    DrawRectangle(
        0, 0,
        SCREEN_WIDTH,
        SCREEN_HEIGHT,
        Fade(BLACK, 0.8f)
    );

    DrawText(
        "GAME OVER",
        260, 190, 50, RED
    );

    DrawText(
        TextFormat("FINAL SCORE : %d", score),
        290, 270, 25, YELLOW
    );

    DrawText(
        "PRESS R TO RESTART",
        265, 350, 25, WHITE
    );

    DrawText(
        "PRESS ESC TO QUIT",
        285, 400, 20, LIGHTGRAY
    );
}

int main(void)
{
    InitWindow(
        SCREEN_WIDTH,
        SCREEN_HEIGHT,
        "Tetris"
    );

    SetTargetFPS(60);

    // 랜덤 초기화
    SetRandomSeed((unsigned int)time(NULL));

    // 게임 초기화
    ResetGame();

    // 블록 낙하 시간
    float dropTimer = 0.0f;
    float dropInterval = 0.6f;

    while (!WindowShouldClose())
    {
        float deltaTime = GetFrameTime();

        // ESC 종료
        if (IsKeyPressed(KEY_ESCAPE))
        {
            break;
        }

        // -------------------------
        // 게임 오버 상태
        // -------------------------

        if (gameOver)
        {
            if (IsKeyPressed(KEY_R))
            {
                ResetGame();
                dropTimer = 0.0f;
            }
        }

        // -------------------------
        // 게임 진행 중
        // -------------------------

        else
        {
            Piece temp;

            // 왼쪽 이동
            if (IsKeyPressed(KEY_LEFT))
            {
                temp = currentPiece;
                temp.x--;

                if (!CheckCollision(temp))
                {
                    currentPiece = temp;
                }
            }

            // 오른쪽 이동
            if (IsKeyPressed(KEY_RIGHT))
            {
                temp = currentPiece;
                temp.x++;

                if (!CheckCollision(temp))
                {
                    currentPiece = temp;
                }
            }

            // 블록 회전
            if (IsKeyPressed(KEY_UP))
            {
                temp = currentPiece;

                temp.rotation = (temp.rotation + 1) % 4;

                if (!CheckCollision(temp))
                {
                    currentPiece = temp;
                }
            }

            // 빠른 낙하
            float speed = IsKeyDown(KEY_DOWN) ? 0.05f : dropInterval;

            dropTimer += deltaTime;

            if (dropTimer >= speed)
            {
                dropTimer = 0.0f;

                temp = currentPiece;
                temp.y++;

                if (!CheckCollision(temp))
                {
                    currentPiece = temp;
                }
                else
                {
                    LockPiece();
                }
            }
        }

        // -------------------------
        // 화면 그리기
        // -------------------------

        BeginDrawing();

        ClearBackground(BLACK);

        DrawText(
            "TETRIS",
            340, 10, 30, WHITE
        );

        DrawBoard();

        DrawInformation();

        // 게임 오버 화면
        if (gameOver)
        {
            DrawGameOver();
        }

        EndDrawing();
    }

    CloseWindow();

    return 0;
}

```
