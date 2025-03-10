Welcome to the IT-ELECTIVE wiki!
import pygame
import random
import os

# Initialize pygame
pygame.init()

# Screen settings
WIDTH, HEIGHT = 600, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Pac-Man Clone")

# Colors
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
BLUE = (0, 0, 255)

# Load Pac-Man image with error handling
image_path = "pacman_PNG65.png"
try:
    pacman_image = pygame.image.load(image_path).convert_alpha()
    pacman_image = pygame.transform.scale(pacman_image, (40, 40))
    print("Image loaded successfully!")
except pygame.error as e:
    print("Image load error:", e)
    pacman_image = None  # Prevent crash if image fails to load

# Difficulty levels
levels = {
    "easy": {"player_speed": 5, "ghost_speed": 2, "dot_count": 10},
    "medium": {"player_speed": 5, "ghost_speed": 4, "dot_count": 20},
    "hard": {"player_speed": 5, "ghost_speed": 6, "dot_count": 30}
}

# Function to display difficulty selection screen
def select_difficulty():
    global current_level, player_speed, ghost_speed, dot_count
    font = pygame.font.SysFont("Arial", 40)
    screen.fill(BLACK)
    text = font.render("Select Difficulty:", True, WHITE)
    screen.blit(text, (WIDTH // 4, HEIGHT // 4))
    easy_text = font.render("1. Easy", True, WHITE)
    medium_text = font.render("2. Medium", True, WHITE)
    hard_text = font.render("3. Hard", True, WHITE)
    screen.blit(easy_text, (WIDTH // 4, HEIGHT // 4 + 50))
    screen.blit(medium_text, (WIDTH // 4, HEIGHT // 4 + 100))
    screen.blit(hard_text, (WIDTH // 4, HEIGHT // 4 + 150))
    pygame.display.flip()

    selecting = True
    while selecting:
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                pygame.quit()
                exit()
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_1:
                    current_level = "easy"
                    selecting = False
                elif event.key == pygame.K_2:
                    current_level = "medium"
                    selecting = False
                elif event.key == pygame.K_3:
                    current_level = "hard"
                    selecting = False

    player_speed = levels[current_level]["player_speed"]
    ghost_speed = levels[current_level]["ghost_speed"]
    dot_count = levels[current_level]["dot_count"]

current_level = "easy"
select_difficulty()

# Player settings
player_size = 40
player_x, player_y = WIDTH // 2, HEIGHT // 2

# Ghost settings
ghost_width, ghost_height = 40, 50
ghost_x, ghost_y = random.randint(0, WIDTH - ghost_width), random.randint(0, HEIGHT - ghost_height)

def reset_game():
    global player_x, player_y, ghost_x, ghost_y, dots
    player_x, player_y = WIDTH // 2, HEIGHT // 2
    ghost_x, ghost_y = random.randint(0, WIDTH - ghost_width), random.randint(0, HEIGHT - ghost_height)
    dots = [(random.randint(20, WIDTH - 20), random.randint(20, HEIGHT - 20)) for _ in range(dot_count)]

def game_over():
    font = pygame.font.SysFont("Arial", 50)
    screen.fill(BLACK)
    label = font.render("GAME OVER", True, WHITE)
    screen.blit(label, (WIDTH // 3, HEIGHT // 3))
    pygame.display.flip()
    pygame.time.delay(2000)
    select_difficulty()
    reset_game()

reset_game()

running = True
clock = pygame.time.Clock()

while running:
    screen.fill(BLACK)

    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()
    if keys[pygame.K_LEFT]:
        player_x -= player_speed
    if keys[pygame.K_RIGHT]:
        player_x += player_speed
    if keys[pygame.K_UP]:
        player_y -= player_speed
    if keys[pygame.K_DOWN]:
        player_y += player_speed

    player_x = max(0, min(WIDTH - player_size, player_x))
    player_y = max(0, min(HEIGHT - player_size, player_y))

    if ghost_x < player_x:
        ghost_x += ghost_speed
    elif ghost_x > player_x:
        ghost_x -= ghost_speed
    if ghost_y < player_y:
        ghost_y += ghost_speed
    elif ghost_y > player_y:
        ghost_y -= ghost_speed

    ghost_x = max(0, min(WIDTH - ghost_width, ghost_x))
    ghost_y = max(0, min(HEIGHT - ghost_height, ghost_y))

    if pygame.Rect(player_x, player_y, player_size, player_size).colliderect(pygame.Rect(ghost_x, ghost_y, ghost_width, ghost_height)):
        game_over()

    if pacman_image:
        screen.blit(pacman_image, (player_x, player_y))
    else:
        pygame.draw.rect(screen, WHITE, (player_x, player_y, player_size, player_size))  # Placeholder if image fails
    
    pygame.draw.ellipse(screen, WHITE, (ghost_x, ghost_y, ghost_width, ghost_height))
    pygame.draw.circle(screen, BLUE, (ghost_x + 10, ghost_y + 15), 5)
    pygame.draw.circle(screen, BLUE, (ghost_x + 30, ghost_y + 15), 5)

    for dot in dots[:]:
        pygame.draw.circle(screen, WHITE, dot, 5)
        if pygame.Rect(player_x, player_y, player_size, player_size).collidepoint(dot):
            dots.remove(dot)

    font = pygame.font.SysFont("Arial", 30)
    score_text = font.render(f"Dots Left: {len(dots)}", True, WHITE)
    screen.blit(score_text, (10, 10))

    pygame.display.flip()
    clock.tick(30)

pygame.quit()