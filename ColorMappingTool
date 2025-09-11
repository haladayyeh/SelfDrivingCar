import sys

EPSILON = sys.float_info.epsilon

def convert_to_rgb(minval, maxval, val, colors):
    if minval == maxval:
        return colors[0] if colors else (0, 0, 0)
    
    val = max(minval, min(maxval, val))
    
    i_f = float(val - minval) / float(maxval - minval) * (len(colors) - 1)
    i, f = int(i_f // 1), i_f % 1

    if f < EPSILON or i >= len(colors) - 1:
        return colors[min(i, len(colors) - 1)]
    
    (r1, g1, b1), (r2, g2, b2) = colors[i], colors[i + 1]
    return (
        int(r1 + f * (r2 - r1)),
        int(g1 + f * (g2 - g1)),
        int(b1 + f * (b2 - b1))
    )

def generate_gradient(minval, maxval, steps, colors):
    if steps <= 0:
        return []
    
    delta = float(maxval - minval) / steps
    gradient = []
    
    for i in range(steps + 1):
        val = minval + i * delta
        rgb = convert_to_rgb(minval, maxval, val, colors)
        gradient.append((val, rgb))
    
    return gradient

def print_gradient(gradient):
    print('  Value     R    G    B    Hex')
    print('-' * 35)
    for val, (r, g, b) in gradient:
        hex_color = '#{:02X}{:02X}{:02X}'.format(r, g, b)
        print('{:6.3f} -> ({:3d}, {:3d}, {:3d}) {}'.format(val, r, g, b, hex_color))

def create_color_palette(palette_name='default'):
    palettes = {
        'default': [(0, 0, 255), (0, 255, 0), (255, 0, 0)],
        'heat': [(0, 0, 0), (255, 0, 0), (255, 255, 0), (255, 255, 255)],
        'cool': [(0, 255, 255), (0, 0, 255), (255, 0, 255)],
        'rainbow': [(255, 0, 0), (255, 165, 0), (255, 255, 0), (0, 255, 0), (0, 0, 255), (75, 0, 130), (238, 130, 238)],
        'ocean': [(0, 0, 139), (0, 100, 200), (0, 191, 255), (135, 206, 250)],
        'sunset': [(255, 94, 77), (255, 154, 0), (255, 206, 84), (255, 238, 173)]
    }
    return palettes.get(palette_name, palettes['default'])

if __name__ == '__main__':
    minval, maxval = 0, 100
    steps = 20
    
    print("Available palettes: default, heat, cool, rainbow, ocean, sunset")
    palette_name = 'heat'
    colors = create_color_palette(palette_name)
    
    print(f"\nUsing '{palette_name}' palette:")
    print(f"Range: {minval} to {maxval}, Steps: {steps}")
    print(f"Colors: {colors}\n")
    
    gradient = generate_gradient(minval, maxval, steps, colors)
    print_gradient(gradient)
    
    print(f"\nExample usage:")
    test_values = [0, 25, 50, 75, 100]
    for test_val in test_values:
        rgb = convert_to_rgb(minval, maxval, test_val, colors)
        hex_color = '#{:02X}{:02X}{:02X}'.format(*rgb)
        print(f"Value {test_val:3d} -> RGB{rgb} -> {hex_color}")
