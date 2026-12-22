import numpy as np
import matplotlib.pyplot as plt
from matplotlib.animation import FuncAnimation, PillowWriter

# إعداد الخلفية الداكنة
plt.style.use("dark_background")
fig, ax = plt.subplots(figsize=(7, 9), dpi=120)
fig.patch.set_facecolor("#050508")
ax.set_facecolor("#050508")
ax.set_xlim(-6.5, 6.5)
ax.set_ylim(-6.0, 9.5)
ax.set_aspect("equal")
ax.axis("off")

rng = np.random.default_rng(42)

# 1) خطوط التغليف المخروطية (Cone wrap mesh)
theta_cone = np.linspace(-np.pi * 0.48, np.pi * 0.48, 28)
cone_lines = []
for th in theta_cone:
    x_top = 4.6 * np.sin(th)
    y_top = 3.2 + 0.55 * np.cos(th)
    x_bot = 0.25 * np.sin(th)
    y_bot = -3.4
    line, = ax.plot([x_bot, x_top], [y_bot, y_top], color="#e8d8c8", alpha=0.22, lw=0.8)
    cone_lines.append(line)

# شبكة أفقية للتغليف
for r in np.linspace(0.25, 0.95, 6):
    t = np.linspace(-np.pi * 0.48, np.pi * 0.48, 80)
    xb = 0.25 * np.sin(t)
    yb = -3.4
    xt = 4.6 * np.sin(t)
    yt = 3.2 + 0.55 * np.cos(t)
    ax.plot(xb + r * (xt - xb), yb + r * (yt - yb), color="#f2e4d5", alpha=0.14, lw=0.7)

# 2) شريطة / فيونكة الباقة
t_bow = np.linspace(0, 2 * np.pi, 400)
bow_scale = 2.15
x_bow = bow_scale * np.sin(t_bow) * (1 + 0.25 * np.cos(2 * t_bow))
y_bow = -2.2 + 1.15 * np.sin(2 * t_bow) * 0.75
ax.plot(x_bow, y_bow, color="#f6e7d4", lw=2.2, alpha=0.9)
ax.plot(x_bow * 0.92, y_bow - 0.12, color="#d9b38c", lw=1.2, alpha=0.65)

# أشرطة متدلية أسفل الفيونكة
for sign in (-1, 1):
    s = np.linspace(0, 1, 50)
    xr = sign * (0.4 + 1.4 * s + 0.25 * np.sin(6 * s))
    yr = -2.5 - 3.0 * s
    ax.plot(xr, yr, color="#f6e7d4", lw=2.0, alpha=0.85)

# 3) الورود الحلزونية داخل الباقة (مواضع، أحجام، ألوان)
roses = [
    (0.0, 4.3, 1.55, "#f7c6d0"),
    (-1.75, 3.6, 1.35, "#e8a5b8"),
    (1.80, 3.55, 1.35, "#f4d5dc"),
    (-1.05, 5.55, 1.25, "#ffdbe3"),
    (1.15, 5.45, 1.28, "#e39ab0"),
    (0.0, 6.45, 1.15, "#fff0f3"),
    (-2.35, 4.9, 1.05, "#d88ca4"),
    (2.35, 4.85, 1.05, "#f0bcc8"),
]

rose_artists = []
for cx, cy, rad, col in roses:
    # بتلات حلزونية متعددة الطبقات
    for layer in range(1, 6):
        frac = layer / 5.0
        ang = np.linspace(0, 2 * np.pi, 90) + layer * 0.5
        r_pet = rad * frac * (0.78 + 0.22 * np.cos(5 * ang))
        px = cx + r_pet * np.cos(ang)
        py = cy + r_pet * 0.78 * np.sin(ang)
        ln, = ax.plot(px, py, color=col, lw=1.05, alpha=0.35 + 0.55 * frac)
        rose_artists.append(ln)

# 4) جسيمات لامعة ومدارات حول الباقة
n_stars = 180
star_x = rng.uniform(-6.0, 6.0, n_stars)
star_y = rng.uniform(-5.5, 9.0, n_stars)
star_sizes = rng.uniform(4, 26, n_stars)
star_phases = rng.uniform(0, 2 * np.pi, n_stars)
stars = ax.scatter(star_x, star_y, s=star_sizes, c="#fff6e5", alpha=0.7, edgecolors="none")

# حلقات مدارية متحركة
orbit_t = np.linspace(0, 2 * np.pi, 200)
orbit_line, = ax.plot([], [], color="#ffdce5", lw=1.0, alpha=0.45)

# 5) فراشات متحركة
butterfly_centers = np.array([
    [-2.8, 6.8],
    [2.7, 6.4],
    [0.3, 8.1],
])
butterfly_scatter = ax.scatter(
    butterfly_centers[:, 0],
    butterfly_centers[:, 1],
    s=95,
    c="#ffffff",
    marker="*",
    alpha=0.95,
)

def update(frame):
    t = frame * 0.08

    # وميض النجوم
    alphas = 0.25 + 0.75 * (0.5 + 0.5 * np.sin(t * 1.8 + star_phases))
    colors = np.column_stack([
        np.ones(n_stars),
        np.full(n_stars, 0.94),
        np.full(n_stars, 0.88),
        alphas,
    ])
    stars.set_facecolors(colors)

    # مدار مائل يدور حول الباقة
    angle = 0.35 * np.sin(t * 0.4)
    rx, ry = 4.4, 1.55
    ox = rx * np.cos(orbit_t)
    oy = ry * np.sin(orbit_t)
    ox_rot = ox * np.cos(angle) - oy * np.sin(angle)
    oy_rot = ox * np.sin(angle) + oy * np.cos(angle) + 4.3
    orbit_line.set_data(ox_rot, oy_rot)

    # حركة الفراشات
    bx = butterfly_centers[:, 0] + 0.55 * np.sin(t * 1.2 + np.arange(3))
    by = butterfly_centers[:, 1] + 0.45 * np.cos(t * 1.5 + np.arange(3) * 1.7)
    butterfly_scatter.set_offsets(np.column_stack([bx, by]))

    # نبض خفيف للطبقات
    for i, ln in enumerate(rose_artists):
        pulse = 0.5 + 0.5 * np.sin(t * 1.3 + i * 0.2)
        ln.set_alpha(min(1.0, 0.35 + 0.45 * pulse))

    return [stars, orbit_line, butterfly_scatter, *rose_artists]

anim = FuncAnimation(fig, update, frames=120, interval=50, blit=False)

# لحفظه كـ GIF (يتطلب pillow)
anim.save("bouquet.gif", writer=PillowWriter(fps=20))

# أو للعرض المباشر:
# plt.show()
print("Saved bouquet.gif")
