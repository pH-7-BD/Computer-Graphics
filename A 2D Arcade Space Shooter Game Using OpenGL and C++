#ifdef __APPLE__
#include <GLUT/glut.h>
#else
#include <GL/glut.h>
#endif

#include <iostream>
#include <vector>
#include <cstdlib>
#include <ctime>
#include <cmath>
#include <string>
#include <algorithm>

const int WIDTH = 600;
const int HEIGHT = 800;
const float PI = 3.14159265f;

enum GameState { MENU, PLAYING, PAUSED, GAME_OVER };
GameState gameState = MENU;

float playerX = WIDTH / 2.0f;
float playerY = 100.0f;
float playerSpeed = 7.4f;
float currentTilt = 0.0f;
int health = 100;
int maxHealth = 100;
bool hasShield = false;

int weaponLevel = 1;
int powerUpTimer = 0;
float screenShake = 0.0f;
float damageFlash = 0.0f;

bool keyLeft = false, keyRight = false, keyUp = false, keyDown = false, keySpace = false;
int fireCooldown = 0;

int score = 0;
int highScore = 0;
int nextBossScore = 150;
int comboCount = 0;
int comboTimer = 0;

struct Bullet {
    float x, y, vx, vy;
    bool active;
};

struct Asteroid {
    float x, y, vx, vy;
    float radius, angle, rotSpeed;
    int hp;
    bool active;
};

struct UFO {
    float x, y, vx, vy;
    int shootTimer;
    bool active;
};

struct PowerUp {
    float x, y;
    int type;
    bool active;
};

struct Boss {
    bool active;
    float x, y, vx;
    int hp, maxHp;
    int shootTimer;
    int laserTimer;
    bool firingLaser;
    float domePulse;
} boss = {false, WIDTH / 2.0f, HEIGHT - 110.0f, 3.2f, 300, 300, 0, 0, false, 0.0f};

struct Particle {
    float x, y, vx, vy;
    float r, g, b, alpha, size;
};

struct FloatingText {
    float x, y, vy, alpha;
    std::string text;
    float r, g, b;
};

struct Star {
    float x, y, speed, size, brightness;
};

std::vector<Bullet> bullets;
std::vector<Bullet> enemyBullets;
std::vector<Asteroid> asteroids;
std::vector<UFO> ufos;
std::vector<PowerUp> powerUps;
std::vector<Particle> particles;
std::vector<FloatingText> floatingTexts;
std::vector<Star> stars;

void drawText(float x, float y, std::string text, void* font = GLUT_BITMAP_HELVETICA_18) {
    glRasterPos2f(x, y);
    for (char c : text) {
        glutBitmapCharacter(font, c);
    }
}

void drawCircle(float cx, float cy, float r, int segments = 24, bool filled = true) {
    glBegin(filled ? GL_TRIANGLE_FAN : GL_LINE_LOOP);
    if (filled) glVertex2f(cx, cy);
    for (int i = 0; i <= segments; i++) {
        float theta = 2.0f * PI * float(i) / float(segments);
        glVertex2f(cx + r * cosf(theta), cy + r * sinf(theta));
    }
    glEnd();
}

void initStars() {
    stars.clear();
    for (int i = 0; i < 95; i++) {
        stars.push_back({
            (float)(rand() % WIDTH),
            (float)(rand() % HEIGHT),
            0.8f + (rand() % 32) / 10.0f,
            1.0f + (rand() % 2),
            0.35f + (rand() % 65) / 100.0f
        });
    }
}

void addFloatingText(float x, float y, std::string txt, float r, float g, float b) {
    floatingTexts.push_back({x, y, 1.2f, 1.0f, txt, r, g, b});
}

void drawPlayer(float x, float y) {
    float wingSpan = 36.0f - fabs(currentTilt) * 0.7f;
    float noseShift = currentTilt * 0.5f;

    float flameLen = keyUp ? 25.0f : (keyDown ? 8.0f : 15.0f);
    flameLen += (rand() % 6);

    glColor3f(0.1f, 0.65f, 1.0f);
    glBegin(GL_TRIANGLES);
        glVertex2f(x - 8, y - 22);
        glVertex2f(x + 8, y - 22);
        glVertex2f(x, y - 22 - flameLen);
    glEnd();

    glColor3f(0.75f, 0.96f, 1.0f);
    glBegin(GL_TRIANGLES);
        glVertex2f(x - 4, y - 22);
        glVertex2f(x + 4, y - 22);
        glVertex2f(x, y - 22 - flameLen * 0.6f);
    glEnd();

    glColor3f(0.86f, 0.89f, 0.94f);
    glBegin(GL_POLYGON);
        glVertex2f(x, y + 15);
        glVertex2f(x - wingSpan, y - 16);
        glVertex2f(x - wingSpan + 6, y - 24);
        glVertex2f(x, y - 12);
        glVertex2f(x + wingSpan - 6, y - 24);
        glVertex2f(x + wingSpan, y - 16);
    glEnd();

    glColor3f(1.0f, 0.45f, 0.1f);
    glBegin(GL_TRIANGLES);
        glVertex2f(x - 14, y + 2);
        glVertex2f(x - wingSpan + 2, y - 16);
        glVertex2f(x - 14, y - 14);

        glVertex2f(x + 14, y + 2);
        glVertex2f(x + wingSpan - 2, y - 16);
        glVertex2f(x + 14, y - 14);
    glEnd();

    glColor3f(0.96f, 0.97f, 1.0f);
    glBegin(GL_POLYGON);
        glVertex2f(x + noseShift, y + 38);
        glVertex2f(x - 11, y + 4);
        glVertex2f(x - 10, y - 22);
        glVertex2f(x + 10, y - 22);
        glVertex2f(x + 11, y + 4);
    glEnd();

    glColor3f(0.05f, 0.78f, 0.92f);
    glBegin(GL_POLYGON);
        glVertex2f(x + noseShift * 0.7f, y + 18);
        glVertex2f(x - 5, y + 2);
        glVertex2f(x, y - 6);
        glVertex2f(x + 5, y + 2);
    glEnd();

    if (hasShield) {
        glColor4f(0.1f, 0.9f, 1.0f, 0.22f);
        drawCircle(x, y + 4, 46.0f, 32, true);
        glLineWidth(2.0f);
        glColor4f(0.3f, 0.95f, 1.0f, 0.85f);
        drawCircle(x, y + 4, 46.0f, 32, false);
        glLineWidth(1.0f);
    }
}

void drawAsteroid(const Asteroid& a) {
    glPushMatrix();
    glTranslatef(a.x, a.y, 0.0f);
    glRotatef(a.angle, 0.0f, 0.0f, 1.0f);

    glColor3f(0.46f, 0.43f, 0.39f);
    glBegin(GL_POLYGON);
        glVertex2f(a.radius * 0.9f, 0.0f);
        glVertex2f(a.radius * 0.6f, a.radius * 0.75f);
        glVertex2f(-a.radius * 0.1f, a.radius * 0.95f);
        glVertex2f(-a.radius * 0.8f, a.radius * 0.6f);
        glVertex2f(-a.radius * 0.95f, -a.radius * 0.2f);
        glVertex2f(-a.radius * 0.5f, -a.radius * 0.85f);
        glVertex2f(a.radius * 0.2f, -a.radius * 0.9f);
        glVertex2f(a.radius * 0.85f, -a.radius * 0.45f);
    glEnd();

    glColor3f(0.31f, 0.29f, 0.27f);
    drawCircle(a.radius * 0.25f, a.radius * 0.2f, a.radius * 0.25f, 12);
    drawCircle(-a.radius * 0.3f, -a.radius * 0.25f, a.radius * 0.2f, 12);

    glPopMatrix();
}

void drawUFO(float x, float y) {
    glColor3f(0.2f, 0.95f, 0.5f);
    drawCircle(x, y + 6, 14.0f, 18);

    glColor3f(0.55f, 0.25f, 0.85f);
    glBegin(GL_POLYGON);
        glVertex2f(x - 28, y);
        glVertex2f(x - 16, y + 8);
        glVertex2f(x + 16, y + 8);
        glVertex2f(x + 28, y);
        glVertex2f(x + 16, y - 8);
        glVertex2f(x - 16, y - 8);
    glEnd();

    glColor3f(1.0f, 0.9f, 0.2f);
    drawCircle(x - 14, y, 2.5f, 8);
    drawCircle(x, y, 2.5f, 8);
    drawCircle(x + 14, y, 2.5f, 8);
}

void drawBoss() {
    if (!boss.active) return;
    float x = boss.x;
    float y = boss.y;

    if (boss.laserTimer > 110 && boss.laserTimer <= 160) {
        glColor4f(1.0f, 0.1f, 0.2f, 0.45f);
        glLineWidth(2.0f);
        glBegin(GL_LINES);
            glVertex2f(x, y - 15);
            glVertex2f(x, 0);
        glEnd();
        glLineWidth(1.0f);
    }

    if (boss.firingLaser) {
        glColor4f(1.0f, 0.15f, 0.35f, 0.35f);
        glBegin(GL_QUADS);
            glVertex2f(x - 22, y - 15); glVertex2f(x + 22, y - 15);
            glVertex2f(x + 22, 0);      glVertex2f(x - 22, 0);
        glEnd();

        glColor3f(1.0f, 0.85f, 0.92f);
        glBegin(GL_QUADS);
            glVertex2f(x - 8, y - 15); glVertex2f(x + 8, y - 15);
            glVertex2f(x + 8, 0);      glVertex2f(x - 8, 0);
        glEnd();
    }

    float pulse = 0.7f + 0.3f * sinf(boss.domePulse);
    glColor3f(0.1f * pulse, 0.95f * pulse, 0.45f * pulse);
    drawCircle(x, y + 18, 42.0f, 28);

    glColor3f(0.35f, 0.15f, 0.55f);
    glBegin(GL_POLYGON);
        glVertex2f(x - 105, y);
        glVertex2f(x - 65, y + 24);
        glVertex2f(x + 65, y + 24);
        glVertex2f(x + 105, y);
        glVertex2f(x + 70, y - 24);
        glVertex2f(x - 70, y - 24);
    glEnd();

    glColor3f(1.0f, 0.2f, 0.4f);
    drawCircle(x, y - 12, 14.0f, 16);
    drawCircle(x - 55, y - 10, 8.0f, 12);
    drawCircle(x + 55, y - 10, 8.0f, 12);

    float barW = 160.0f, barH = 10.0f;
    float bx = x - barW / 2.0f, by = y + 66.0f;
    glColor3f(0.2f, 0.2f, 0.25f);
    glBegin(GL_QUADS);
        glVertex2f(bx - 2, by - 2); glVertex2f(bx + barW + 2, by - 2);
        glVertex2f(bx + barW + 2, by + barH + 2); glVertex2f(bx - 2, by + barH + 2);
    glEnd();

    float ratio = (float)boss.hp / boss.maxHp;
    glColor3f(0.2f, 0.95f, 0.45f);
    glBegin(GL_QUADS);
        glVertex2f(bx, by); glVertex2f(bx + barW * ratio, by);
        glVertex2f(bx + barW * ratio, by + barH); glVertex2f(bx, by + barH);
    glEnd();
}

void drawPowerUp(const PowerUp& p) {
    if (p.type == 1) {
        glColor3f(1.0f, 0.85f, 0.0f);
        drawCircle(p.x, p.y, 14.0f);
        glColor3f(0.0f, 0.0f, 0.0f);
        drawText(p.x - 7, p.y - 6, "W");
    } else if (p.type == 2) {
        glColor3f(0.15f, 0.85f, 0.35f);
        drawCircle(p.x, p.y, 14.0f);
        glColor3f(1.0f, 1.0f, 1.0f);
        drawText(p.x - 5, p.y - 6, "+");
    } else {
        glColor3f(0.1f, 0.85f, 1.0f);
        drawCircle(p.x, p.y, 14.0f);
        glColor3f(0.0f, 0.0f, 0.0f);
        drawText(p.x - 6, p.y - 6, "S");
    }
}

void drawBullet(float x, float y, bool isEnemy = false) {
    if (isEnemy) {
        glColor4f(0.2f, 1.0f, 0.4f, 0.4f);
        drawCircle(x, y, 8.0f);
        glColor3f(0.8f, 1.0f, 0.8f);
        drawCircle(x, y, 4.0f);
    } else {
        glColor4f(0.1f, 0.85f, 1.0f, 0.4f);
        glBegin(GL_QUADS);
            glVertex2f(x - 4.0f, y - 4); glVertex2f(x + 4.0f, y - 4);
            glVertex2f(x + 4.0f, y + 18); glVertex2f(x - 4.0f, y + 18);
        glEnd();
        glColor3f(0.8f, 0.98f, 1.0f);
        glBegin(GL_QUADS);
            glVertex2f(x - 2.0f, y); glVertex2f(x + 2.0f, y);
            glVertex2f(x + 2.0f, y + 16); glVertex2f(x - 2.0f, y + 16);
        glEnd();
    }
}

void drawHealthBar() {
    float barWidth = 160.0f, barHeight = 16.0f;
    float x = WIDTH - barWidth - 20.0f, y = HEIGHT - 34.0f;

    glColor3f(0.25f, 0.25f, 0.3f);
    glBegin(GL_QUADS);
        glVertex2f(x - 2, y - 2); glVertex2f(x + barWidth + 2, y - 2);
        glVertex2f(x + barWidth + 2, y + barHeight + 2); glVertex2f(x - 2, y + barHeight + 2);
    glEnd();

    float ratio = (float)health / maxHealth;
    if (ratio > 0.5f) glColor3f(0.2f, 0.85f, 0.3f);
    else if (ratio > 0.25f) glColor3f(1.0f, 0.75f, 0.0f);
    else glColor3f(1.0f, 0.2f, 0.2f);

    glBegin(GL_QUADS);
        glVertex2f(x, y); glVertex2f(x + barWidth * ratio, y);
        glVertex2f(x + barWidth * ratio, y + barHeight); glVertex2f(x, y + barHeight);
    glEnd();

    glColor3f(1.0f, 1.0f, 1.0f);
    drawText(x - 45, y + 2, "HP:");
}

void spawnParticles(float x, float y, int count, float r, float g, float b, float speedScale = 1.0f) {
    for (int i = 0; i < count; i++) {
        float angle = ((rand() % 360) * PI) / 180.0f;
        float speed = (1.5f + (rand() % 45) / 10.0f) * speedScale;
        particles.push_back({x, y, cosf(angle) * speed, sinf(angle) * speed, r, g, b, 1.0f, 2.5f + (rand() % 4)});
    }
}

void spawnAsteroid() {
    float r = 18.0f + (rand() % 18);
    float rx = 40 + (rand() % (WIDTH - 80));
    float vx = ((rand() % 20) - 10) / 10.0f;
    float vy = -(2.5f + (rand() % 20) / 10.0f + score * 0.01f);
    int hp = (r > 28.0f) ? 30 : 10;
    asteroids.push_back({rx, (float)HEIGHT + 40, vx, vy, r, 0.0f, ((rand() % 6) - 3) * 1.2f, hp, true});
}

void spawnUFO() {
    float rx = 50 + (rand() % (WIDTH - 100));
    float vx = (rand() % 2 == 0) ? 2.5f : -2.5f;
    ufos.push_back({rx, (float)HEIGHT + 30, vx, -2.2f, 0, true});
}

void spawnBoss() {
    boss.active = true;
    boss.x = WIDTH / 2.0f;
    boss.y = HEIGHT + 70.0f;
    boss.vx = 3.2f;
    boss.maxHp = 280 + (score / 2);
    boss.hp = boss.maxHp;
    boss.shootTimer = 0;
    boss.laserTimer = 0;
    boss.firingLaser = false;
}

void registerKill(float x, float y, int basePoints) {
    comboCount++;
    comboTimer = 90;
    int multiplier = std::min(4, 1 + comboCount / 3);
    int gained = basePoints * multiplier;
    score += gained;
    if (score > highScore) highScore = score;

    std::string label = "+" + std::to_string(gained);
    if (multiplier > 1) label += " (" + std::to_string(multiplier) + "x)";
    addFloatingText(x - 15, y, label, 1.0f, 0.95f, 0.3f);
}

void takeDamage(int dmg, float hitX, float hitY) {
    if (hasShield) {
        hasShield = false;
        screenShake = 6.0f;
        spawnParticles(playerX, playerY, 20, 0.1f, 0.9f, 1.0f, 1.2f);
        addFloatingText(playerX - 30, playerY + 30, "SHIELD BLOCK!", 0.2f, 0.95f, 1.0f);
        return;
    }
    health -= dmg;
    comboCount = 0;
    screenShake = 10.0f;
    damageFlash = 0.35f;
    spawnParticles(hitX, hitY, 18, 1.0f, 0.4f, 0.1f, 1.0f);
}

void resetGame() {
    playerX = WIDTH / 2.0f;
    playerY = 100.0f;
    currentTilt = 0.0f;
    health = maxHealth;
    hasShield = false;
    score = 0;
    comboCount = 0;
    comboTimer = 0;
    nextBossScore = 150;
    weaponLevel = 1;
    powerUpTimer = 0;
    screenShake = 0.0f;
    damageFlash = 0.0f;
    boss.active = false;
    gameState = PLAYING;
    bullets.clear();
    enemyBullets.clear();
    asteroids.clear();
    ufos.clear();
    powerUps.clear();
    particles.clear();
    floatingTexts.clear();
}

void display() {
    glClear(GL_COLOR_BUFFER_BIT);
    glPushMatrix();

    if (screenShake > 0.1f && gameState == PLAYING) {
        float sx = ((rand() % 100) / 50.0f - 1.0f) * screenShake;
        float sy = ((rand() % 100) / 50.0f - 1.0f) * screenShake;
        glTranslatef(sx, sy, 0.0f);
    }

    for (const auto& s : stars) {
        glColor3f(s.brightness * 0.85f, s.brightness * 0.9f, s.brightness);
        glPointSize(s.size);
        glBegin(GL_POINTS);
            glVertex2f(s.x, s.y);
        glEnd();
    }

    if (gameState == MENU) {
        drawPlayer(WIDTH / 2.0f, HEIGHT / 2.0f + 90.0f);
        glColor3f(0.2f, 0.9f, 1.0f);
        drawText(WIDTH / 2.0f - 115, HEIGHT / 2.0f + 10, "SPACE DEFENDER PRO", GLUT_BITMAP_TIMES_ROMAN_24);
        glColor3f(1.0f, 1.0f, 1.0f);
        drawText(WIDTH / 2.0f - 110, HEIGHT / 2.0f - 35, "Move: Arrow Keys | Shoot: Space");
        drawText(WIDTH / 2.0f - 70, HEIGHT / 2.0f - 65, "Pause: 'P' | Quit: 'ESC'");
        glColor3f(1.0f, 0.9f, 0.2f);
        drawText(WIDTH / 2.0f - 95, HEIGHT / 2.0f - 115, "Press ENTER to Launch");
    } else if (gameState == PLAYING || gameState == PAUSED) {
        for (const auto& pt : particles) {
            glColor4f(pt.r, pt.g, pt.b, pt.alpha);
            drawCircle(pt.x, pt.y, pt.size, 10);
        }

        drawPlayer(playerX, playerY);

        for (const auto& b : bullets) if (b.active) drawBullet(b.x, b.y, false);
        for (const auto& eb : enemyBullets) if (eb.active) drawBullet(eb.x, eb.y, true);
        for (const auto& a : asteroids) if (a.active) drawAsteroid(a);
        for (const auto& u : ufos) if (u.active) drawUFO(u.x, u.y);
        for (const auto& p : powerUps) if (p.active) drawPowerUp(p);

        drawBoss();

        for (const auto& ft : floatingTexts) {
            glColor4f(ft.r, ft.g, ft.b, ft.alpha);
            drawText(ft.x, ft.y, ft.text, GLUT_BITMAP_HELVETICA_12);
        }

        if (damageFlash > 0.01f) {
            glColor4f(1.0f, 0.1f, 0.1f, damageFlash);
            glBegin(GL_QUADS);
                glVertex2f(0, 0); glVertex2f(WIDTH, 0);
                glVertex2f(WIDTH, HEIGHT); glVertex2f(0, HEIGHT);
            glEnd();
        }

        glColor3f(1.0f, 1.0f, 1.0f);
        drawText(20, HEIGHT - 32, "Score: " + std::to_string(score));
        glColor3f(0.7f, 0.85f, 1.0f);
        drawText(20, HEIGHT - 56, "Best: " + std::to_string(highScore));

        if (weaponLevel > 1) {
            glColor3f(1.0f, 0.9f, 0.2f);
            drawText(20, HEIGHT - 80, "Plasma: " + std::to_string(weaponLevel) + "x");
        }
        if (hasShield) {
            glColor3f(0.2f, 0.95f, 1.0f);
            drawText(20, HEIGHT - 104, "Shield: ON");
        }
        drawHealthBar();

        if (gameState == PAUSED) {
            glColor4f(0.0f, 0.0f, 0.0f, 0.6f);
            glBegin(GL_QUADS);
                glVertex2f(0, 0); glVertex2f(WIDTH, 0);
                glVertex2f(WIDTH, HEIGHT); glVertex2f(0, HEIGHT);
            glEnd();
            glColor3f(1.0f, 0.9f, 0.2f);
            drawText(WIDTH / 2.0f - 45, HEIGHT / 2.0f + 10, "PAUSED", GLUT_BITMAP_TIMES_ROMAN_24);
            glColor3f(1.0f, 1.0f, 1.0f);
            drawText(WIDTH / 2.0f - 85, HEIGHT / 2.0f - 25, "Press 'P' to Resume");
        }
    } else if (gameState == GAME_OVER) {
        for (const auto& pt : particles) {
            glColor4f(pt.r, pt.g, pt.b, pt.alpha);
            drawCircle(pt.x, pt.y, pt.size, 10);
        }
        glColor3f(1.0f, 0.3f, 0.3f);
        drawText(WIDTH / 2.0f - 65, HEIGHT / 2.0f + 40, "GAME OVER!", GLUT_BITMAP_TIMES_ROMAN_24);
        glColor3f(1.0f, 1.0f, 1.0f);
        drawText(WIDTH / 2.0f - 65, HEIGHT / 2.0f, "Final Score: " + std::to_string(score));
        glColor3f(1.0f, 0.9f, 0.2f);
        drawText(WIDTH / 2.0f - 65, HEIGHT / 2.0f - 30, "High Score: " + std::to_string(highScore));
        glColor3f(0.8f, 0.9f, 1.0f);
        drawText(WIDTH / 2.0f - 95, HEIGHT / 2.0f - 70, "Press 'R' to Play Again");
    }

    glPopMatrix();
    glutSwapBuffers();
}

void update(int value) {
    if (gameState == PAUSED) {
        glutPostRedisplay();
        glutTimerFunc(16, update, 0);
        return;
    }

    float speedBoost = (gameState == PLAYING && keyUp) ? 1.5f : ((gameState == PLAYING && keyDown) ? 0.7f : 1.0f);
    for (auto& s : stars) {
        s.y -= s.speed * speedBoost;
        if (s.y < 0) { s.y = HEIGHT; s.x = rand() % WIDTH; }
    }

    for (auto& pt : particles) {
        pt.x += pt.vx; pt.y += pt.vy;
        pt.alpha -= 0.035f; pt.size *= 0.96f;
    }
    particles.erase(std::remove_if(particles.begin(), particles.end(), [](const Particle& pt) { return pt.alpha <= 0; }), particles.end());

    if (gameState == PLAYING) {
        if (screenShake > 0.0f) screenShake *= 0.85f;
        if (damageFlash > 0.0f) damageFlash -= 0.03f;
        if (comboTimer > 0) {
            comboTimer--;
            if (comboTimer == 0) comboCount = 0;
        }

        float targetTilt = 0.0f;
        if (keyLeft && playerX > 42) { playerX -= playerSpeed; targetTilt = -8.0f; }
        if (keyRight && playerX < WIDTH - 42) { playerX += playerSpeed; targetTilt = 8.0f; }
        if (keyUp && playerY < HEIGHT - 60) playerY += playerSpeed;
        if (keyDown && playerY > 45) playerY -= playerSpeed;
        currentTilt += (targetTilt - currentTilt) * 0.2f;

        if (powerUpTimer > 0) {
            powerUpTimer--;
            if (powerUpTimer == 0) weaponLevel = 1;
        }

        if (fireCooldown > 0) fireCooldown--;
        if (keySpace && fireCooldown == 0) {
            if (weaponLevel == 1) {
                bullets.push_back({playerX, playerY + 38, 0.0f, 15.0f, true});
            } else if (weaponLevel == 2) {
                bullets.push_back({playerX - 13, playerY + 25, 0.0f, 15.0f, true});
                bullets.push_back({playerX + 13, playerY + 25, 0.0f, 15.0f, true});
            } else {
                bullets.push_back({playerX, playerY + 38, 0.0f, 15.0f, true});
                bullets.push_back({playerX - 16, playerY + 22, -1.3f, 15.0f, true});
                bullets.push_back({playerX + 16, playerY + 22, 1.3f, 15.0f, true});
            }
            fireCooldown = 8;
        }

        for (auto& b : bullets) {
            if (b.active) {
                b.x += b.vx; b.y += b.vy;
                if (b.y > HEIGHT || b.x < 0 || b.x > WIDTH) b.active = false;
            }
        }

        for (auto& eb : enemyBullets) {
            if (eb.active) {
                eb.x += eb.vx; eb.y += eb.vy;
                if (abs(eb.x - playerX) < 26 && abs(eb.y - playerY) < 26) {
                    eb.active = false;
                    takeDamage(15, eb.x, eb.y);
                }
                if (eb.y < 0) eb.active = false;
            }
        }

        for (auto& a : asteroids) {
            if (a.active) {
                a.x += a.vx;
                a.y += a.vy;
                a.angle += a.rotSpeed;
                if (a.x < a.radius || a.x > WIDTH - a.radius) a.vx = -a.vx;

                if (hypot(a.x - playerX, a.y - playerY) < a.radius + 24) {
                    a.active = false;
                    takeDamage(20, a.x, a.y);
                    spawnParticles(a.x, a.y, 18, 0.6f, 0.55f, 0.5f, 1.1f);
                } else if (a.y < -40) {
                    a.active = false;
                }
            }
        }

        for (auto& u : ufos) {
            if (u.active) {
                u.x += u.vx;
                u.y += u.vy;
                if (u.x < 35 || u.x > WIDTH - 35) u.vx = -u.vx;

                u.shootTimer++;
                if (u.shootTimer >= 70) {
                    enemyBullets.push_back({u.x, u.y - 10, 0.0f, -6.5f, true});
                    u.shootTimer = 0;
                }

                if (abs(u.x - playerX) < 35 && abs(u.y - playerY) < 28) {
                    u.active = false;
                    takeDamage(25, u.x, u.y);
                    spawnParticles(u.x, u.y, 20, 0.7f, 0.3f, 1.0f, 1.1f);
                } else if (u.y < -30) {
                    u.active = false;
                }
            }
        }

        if (!boss.active && score >= nextBossScore) spawnBoss();

        if (boss.active) {
            boss.domePulse += 0.1f;
            if (boss.y > HEIGHT - 125.0f) {
                boss.y -= 2.0f;
            } else {
                if (!boss.firingLaser) {
                    boss.x += boss.vx;
                    if (boss.x > WIDTH - 110 || boss.x < 110) boss.vx = -boss.vx;
                }

                boss.shootTimer++;
                if (boss.shootTimer >= 45 && !boss.firingLaser) {
                    enemyBullets.push_back({boss.x - 55, boss.y - 10, -1.0f, -7.2f, true});
                    enemyBullets.push_back({boss.x + 55, boss.y - 10, 1.0f, -7.2f, true});
                    boss.shootTimer = 0;
                }

                boss.laserTimer++;
                if (boss.laserTimer > 160 && boss.laserTimer <= 210) {
                    boss.firingLaser = true;
                    if (abs(playerX - boss.x) < 28 && playerY < boss.y) {
                        takeDamage(2, playerX, playerY);
                    }
                } else if (boss.laserTimer > 210) {
                    boss.firingLaser = false;
                    boss.laserTimer = 0;
                }
            }

            if (abs(playerX - boss.x) < 95 && abs(playerY - boss.y) < 45) {
                takeDamage(2, playerX, playerY);
            }

            for (auto& b : bullets) {
                if (!b.active) continue;
                if (abs(b.x - boss.x) < 95 && abs(b.y - boss.y) < 35) {
                    b.active = false;
                    boss.hp -= 10;
                    spawnParticles(b.x, b.y, 6, 0.2f, 0.95f, 0.5f, 0.6f);

                    if (boss.hp <= 0) {
                        boss.active = false;
                        registerKill(boss.x, boss.y, 100);
                        nextBossScore = score + 220;
                        screenShake = 18.0f;
                        spawnParticles(boss.x, boss.y, 65, 0.8f, 0.3f, 1.0f, 1.8f);
                        powerUps.push_back({boss.x, boss.y, 1, true});
                    }
                }
            }
        }

        for (auto& b : bullets) {
            if (!b.active) continue;
            for (auto& a : asteroids) {
                if (!a.active) continue;
                if (hypot(b.x - a.x, b.y - a.y) < a.radius + 5) {
                    b.active = false;
                    a.hp -= 10;
                    spawnParticles(b.x, b.y, 6, 0.6f, 0.55f, 0.5f, 0.6f);
                    if (a.hp <= 0) {
                        a.active = false;
                        registerKill(a.x, a.y, 10);
                        spawnParticles(a.x, a.y, 18, 0.55f, 0.5f, 0.45f, 1.0f);
                        if (rand() % 6 == 0) powerUps.push_back({a.x, a.y, (rand() % 3) + 1, true});
                    }
                    break;
                }
            }
            if (!b.active) continue;
            for (auto& u : ufos) {
                if (!u.active) continue;
                if (abs(b.x - u.x) < 28 && abs(b.y - u.y) < 18) {
                    b.active = false;
                    u.active = false;
                    registerKill(u.x, u.y, 15);
                    spawnParticles(u.x, u.y, 22, 0.6f, 0.3f, 1.0f, 1.1f);
                    if (rand() % 4 == 0) powerUps.push_back({u.x, u.y, (rand() % 3) + 1, true});
                    break;
                }
            }
        }

        for (auto& p : powerUps) {
            if (p.active) {
                p.y -= 2.8f;
                if (hypot(p.x - playerX, p.y - playerY) < 38) {
                    p.active = false;
                    if (p.type == 1) {
                        weaponLevel = std::min(3, weaponLevel + 1);
                        powerUpTimer = 600;
                        addFloatingText(p.x - 25, p.y, "PLASMA UP!", 1.0f, 0.9f, 0.1f);
                    } else if (p.type == 2) {
                        health = std::min(maxHealth, health + 30);
                        addFloatingText(p.x - 20, p.y, "+30 HP", 0.2f, 0.95f, 0.4f);
                    } else if (p.type == 3) {
                        hasShield = true;
                        addFloatingText(p.x - 25, p.y, "SHIELD!", 0.2f, 0.9f, 1.0f);
                    }
                }
                if (p.y < 0) p.active = false;
            }
        }

        for (auto& ft : floatingTexts) {
            ft.y += ft.vy;
            ft.alpha -= 0.022f;
        }
        floatingTexts.erase(std::remove_if(floatingTexts.begin(), floatingTexts.end(), [](const FloatingText& ft) { return ft.alpha <= 0; }), floatingTexts.end());

        bullets.erase(std::remove_if(bullets.begin(), bullets.end(), [](const Bullet& b) { return !b.active; }), bullets.end());
        enemyBullets.erase(std::remove_if(enemyBullets.begin(), enemyBullets.end(), [](const Bullet& eb) { return !eb.active; }), enemyBullets.end());
        asteroids.erase(std::remove_if(asteroids.begin(), asteroids.end(), [](const Asteroid& a) { return !a.active; }), asteroids.end());
        ufos.erase(std::remove_if(ufos.begin(), ufos.end(), [](const UFO& u) { return !u.active; }), ufos.end());
        powerUps.erase(std::remove_if(powerUps.begin(), powerUps.end(), [](const PowerUp& p) { return !p.active; }), powerUps.end());

        if (health <= 0) {
            health = 0;
            gameState = GAME_OVER;
            spawnParticles(playerX, playerY, 55, 0.2f, 0.8f, 1.0f, 1.5f);
        }

        if (rand() % (boss.active ? 90 : 48) == 0) spawnAsteroid();
        if (rand() % (boss.active ? 160 : 95) == 0) spawnUFO();
    }

    glutPostRedisplay();
    glutTimerFunc(16, update, 0);
}

void specialDown(int key, int x, int y) {
    if (key == GLUT_KEY_LEFT) keyLeft = true;
    if (key == GLUT_KEY_RIGHT) keyRight = true;
    if (key == GLUT_KEY_UP) keyUp = true;
    if (key == GLUT_KEY_DOWN) keyDown = true;
}

void specialUp(int key, int x, int y) {
    if (key == GLUT_KEY_LEFT) keyLeft = false;
    if (key == GLUT_KEY_RIGHT) keyRight = false;
    if (key == GLUT_KEY_UP) keyUp = false;
    if (key == GLUT_KEY_DOWN) keyDown = false;
}

void keyboardDown(unsigned char key, int x, int y) {
    if (key == ' ') keySpace = true;
    else if (key == 13 && gameState == MENU) resetGame();
    else if ((key == 'p' || key == 'P') && (gameState == PLAYING || gameState == PAUSED)) {
        gameState = (gameState == PLAYING) ? PAUSED : PLAYING;
    } else if ((key == 'r' || key == 'R') && gameState == GAME_OVER) {
        resetGame();
    } else if (key == 27) {
        exit(0);
    }
}

void keyboardUp(unsigned char key, int x, int y) {
    if (key == ' ') keySpace = false;
}

void init() {
    glClearColor(0.02f, 0.02f, 0.07f, 1.0f);
    glEnable(GL_BLEND);
    glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
    glEnable(GL_LINE_SMOOTH);
    glEnable(GL_POLYGON_SMOOTH);

    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();
    gluOrtho2D(0, WIDTH, 0, HEIGHT);

    initStars();
}

int main(int argc, char** argv) {
    srand(time(0));
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_DOUBLE | GLUT_RGB);
    glutInitWindowSize(WIDTH, HEIGHT);
    glutInitWindowPosition(400, 100);
    glutCreateWindow("Space Defender Pro - OpenGL");

    init();
    glutDisplayFunc(display);
    glutSpecialFunc(specialDown);
    glutSpecialUpFunc(specialUp);
    glutKeyboardFunc(keyboardDown);
    glutKeyboardUpFunc(keyboardUp);
    glutIgnoreKeyRepeat(1);
    glutTimerFunc(16, update, 0);

    glutMainLoop();
    return 0;
}
