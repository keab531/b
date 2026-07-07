import time
import pyautogui
from pynput import mouse







# --- Configuration ---
# Coordinates to select the text
START_X = 200  
START_Y = 190  
END_X = 890    
END_Y = 640  

# The extra left-click coordinate before the first tab switch
CLICK_X = 890  
CLICK_Y = 640  

# Number of times to repeat
N_TIMES = 2 

# --- Safety Features ---
pyautogui.FAILSAFE = True  
pyautogui.PAUSE = 0.3  

click_detected = False

def on_click(x, y, button, pressed):
    global click_detected
    if button == mouse.Button.left and not pressed:
        click_detected = True
        return False 

def wait_for_user_click(message):
    global click_detected
    click_detected = False
    print(f"👉 {message}")
    
    with mouse.Listener(on_click=on_click) as listener:
        listener.join()

def automated_loop(loops):
    print("Starting in 3 seconds... Switch to your source window!")
    time.sleep(3)
    
    for i in range(loops):
        print(f"\n--- Starting Cycle {i + 1} of {loops} ---")
        
        # 1. Select text
        pyautogui.moveTo(START_X, START_Y)
        pyautogui.mouseDown(button='left')
        pyautogui.moveTo(END_X, END_Y, duration=0.2) 
        pyautogui.mouseUp(button='left')
        
        # 2. Copy text
        pyautogui.hotkey('ctrl', 'c')
        
        # 3. Left click the specific configured spot
        pyautogui.click(CLICK_X, CLICK_Y)
        
        # 4. Change tab (to destination)
        pyautogui.hotkey('ctrl', 'tab')
        
        # 5. WAIT for left-click after the tab change
        wait_for_user_click("Tab changed! Click where you want to paste...")
        
        # 6. Paste text
        pyautogui.hotkey('ctrl', 'v')
        
        # 7. Press Enter
        pyautogui.press('enter')
        
        # 8. Change tab back (to source)
        pyautogui.hotkey('ctrl', 'tab')
        
        # 9. WAIT for left-click after switching back
        wait_for_user_click("Tab changed back! Click on the source page to resume...")
        
        time.sleep(0.5) 
        
    print("\nAll cycles complete!")

if __name__ == "__main__":
    automated_loop(N_TIMES)
