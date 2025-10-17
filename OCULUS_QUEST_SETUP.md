# 🥽 Oculus Quest Setup Guide - WebXR Quantum Simulator

## 📋 Quick Overview

This guide will help you run the Quantum VR Simulator on your **Oculus Quest** (Quest 1, 2, 3, or Pro) using WebXR technology.

---

## ✅ Prerequisites

### Hardware Requirements
- ✓ Oculus Quest headset (any model)
- ✓ WiFi network connection
- ✓ Computer for hosting files (or use online hosting)
- ✓ USB-C cable (optional, for debugging)

### Software Requirements
- ✓ Oculus Quest browser (pre-installed)
- ✓ Developer mode enabled (optional, for testing)
- ✓ Web server (Python, Node.js, or online hosting)

---

## 🚀 Method 1: Local Network (Fastest - Recommended)

### Step 1: Enable Developer Mode (Optional but Recommended)

1. **Install Oculus App on Phone**
   - Download from iOS App Store or Google Play
   - Sign in with your Meta/Facebook account

2. **Enable Developer Mode**
   ```
   Phone App → Settings → Your Headset → Developer Mode → ON
   ```

3. **Accept Developer Terms**
   - You may need to create a developer organization (free)
   - Visit: https://developer.oculus.com/manage/organizations/create/

### Step 2: Host the HTML File Locally

#### Option A: Using Python (Easiest)
```bash
# Navigate to your project folder
cd "c:\Users\Lenovo\Desktop\ar_vr project"

# Python 3 (Most common)
python -m http.server 8080

# Python 2 (if above doesn't work)
python -m SimpleHTTPServer 8080
```

#### Option B: Using Node.js
```bash
# Install http-server globally
npm install -g http-server

# Navigate to project folder
cd "c:\Users\Lenovo\Desktop\ar_vr project"

# Start server
http-server -p 8080
```

#### Option C: Using VS Code Live Server
```
1. Install "Live Server" extension in VS Code
2. Right-click on qubit-vr.html
3. Select "Open with Live Server"
4. Note the URL (usually http://127.0.0.1:5500)
```

### Step 3: Find Your Computer's IP Address

#### On Windows (PowerShell):
```powershell
ipconfig
# Look for "IPv4 Address" under your WiFi adapter
# Example: 192.168.1.100
```

#### On Mac/Linux:
```bash
ifconfig | grep "inet "
# or
ip addr show
```

### Step 4: Access from Oculus Quest

1. **Put on your Oculus Quest headset**

2. **Open the Browser**
   - Press Oculus button on right controller
   - Navigate to "Browser" app
   - Click to open

3. **Enter the URL**
   ```
   http://YOUR_IP_ADDRESS:8080/qubit-vr.html
   
   Example:
   http://192.168.1.100:8080/qubit-vr.html
   ```

4. **Allow WebXR Permissions**
   - Browser will ask for VR permission
   - Click "Allow" or "Enter VR"

5. **Click "Enter VR" Button**
   - You should see a blue "ENTER VR" button
   - Click it with your controller
   - The experience will go fullscreen in VR mode

---

## 🌐 Method 2: Online Hosting (For Remote Access)

### Option A: GitHub Pages (Free)

1. **Create GitHub Repository**
   ```bash
   git init
   git add qubit-vr.html
   git commit -m "Add WebXR quantum simulator"
   git branch -M main
   git remote add origin https://github.com/yourusername/quantum-vr.git
   git push -u origin main
   ```

2. **Enable GitHub Pages**
   - Go to repository Settings
   - Scroll to "Pages" section
   - Source: Deploy from branch
   - Branch: main, folder: / (root)
   - Save

3. **Access URL**
   ```
   https://yourusername.github.io/quantum-vr/qubit-vr.html
   ```

### Option B: Netlify (Free, Drag & Drop)

1. **Go to Netlify**
   - Visit: https://www.netlify.com/

2. **Drag & Drop**
   - Drag your project folder to Netlify
   - Wait for deployment

3. **Get URL**
   - Example: https://random-name-12345.netlify.app/qubit-vr.html

### Option C: Vercel (Free)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Deploy**
   ```bash
   cd "c:\Users\Lenovo\Desktop\ar_vr project"
   vercel
   ```

3. **Follow prompts** and get deployment URL

---

## 🎮 Using the VR Experience

### Desktop Mode (Before VR)

**Keyboard Controls:**
- `H` - Apply Hadamard gate
- `X` - Apply Pauli-X gate
- `Y` - Apply Pauli-Y gate
- `Z` - Apply Pauli-Z gate
- `A` - Add new qubit
- `M` - Measure all qubits
- `R` - Reset circuit

### VR Mode (Inside Quest)

**Controller Functions:**

#### Right Controller (Primary):
- **Trigger (Index finger)**: Select/Interact with qubits
- **Grip (Middle finger)**: (Reserved for future features)
- **Thumbstick**: (Reserved for future features)
- **A/B Buttons**: Menu navigation (future)

#### Left Controller:
- **Trigger**: Select/Interact with qubits
- **Grip**: (Reserved for future features)
- **Thumbstick**: (Reserved for future features)
- **X/Y Buttons**: Options menu (future)

**How to Interact:**
1. **Point at a qubit** with your controller (blue laser pointer)
2. **Pull trigger** to select and apply a random quantum gate
3. **Watch the visual feedback** - qubit glows green when gate is applied
4. **Look around** by physically moving your head
5. **Move in VR space** by physically walking (room-scale VR)

---

## 🐛 Troubleshooting

### Issue 1: "Enter VR" Button Not Appearing

**Causes:**
- Browser doesn't support WebXR
- Not using HTTPS (required for WebXR)

**Solutions:**
1. **Use Quest Browser** (not Chrome or Firefox on Quest)
2. **For local development**, use one of these:
   ```
   http://localhost:8080/qubit-vr.html  ✓ Works
   http://127.0.0.1:8080/qubit-vr.html  ✓ Works
   http://YOUR_LOCAL_IP:8080/...        ✓ Works on same network
   ```
3. **For production**, always use HTTPS:
   ```
   https://yoursite.com/qubit-vr.html
   ```

### Issue 2: Controllers Not Working

**Causes:**
- Controllers not tracked
- JavaScript errors

**Solutions:**
1. **Check Controller Battery** - Put on headset and check battery levels
2. **Re-pair Controllers**:
   ```
   Settings → Devices → Controllers → Pair New Controller
   ```
3. **Check Browser Console** (Developer Mode required):
   - Open browser
   - Press Oculus button → Settings → See All → Developer → Browser Console

### Issue 3: Performance Issues / Laggy

**Causes:**
- Too many qubits
- Complex calculations
- Quest hardware limitations

**Solutions:**
1. **Reduce Qubit Count** (start with 3-5 qubits)
2. **Close Other Apps** on Quest
3. **Restart Quest Headset**
4. **Optimize Code**:
   ```javascript
   // In the code, reduce particle count or effects
   // Simplify animations
   ```

### Issue 4: Black Screen in VR

**Causes:**
- Three.js not loaded
- JavaScript errors

**Solutions:**
1. **Check Internet Connection** - Three.js loads from CDN
2. **Wait for Loading** - Give it 5-10 seconds
3. **Refresh Page** - Pull trigger on refresh icon
4. **Check Browser Console** for errors

### Issue 5: Can't Access from Quest

**Causes:**
- Wrong IP address
- Firewall blocking
- Different WiFi networks

**Solutions:**
1. **Verify Same Network**: Computer and Quest must be on same WiFi
2. **Disable Firewall Temporarily**:
   ```
   Windows: Settings → Windows Security → Firewall
   Allow app through firewall → Python/Node.js
   ```
3. **Check Server is Running**:
   ```
   Open browser on computer:
   http://localhost:8080/qubit-vr.html
   Should work first on computer
   ```
4. **Try Different Port**:
   ```bash
   python -m http.server 8000  # Try 8000 instead of 8080
   ```

---

## 🔒 Security Considerations

### Local Network
- ✓ **Safest** - Only accessible on your local network
- ✓ No internet required
- ✓ Fast loading times

### Public Hosting
- ⚠️ **Use HTTPS** - Required for WebXR
- ⚠️ Anyone with link can access
- ✓ Access from anywhere
- ✓ No local server needed

### Recommended for Development
```
Development: Local network (Method 1)
Production:  GitHub Pages or Netlify with HTTPS (Method 2)
```

---

## 📊 Performance Tips

### Optimize for Quest Hardware

1. **Reduce Complexity**
   ```javascript
   // Fewer qubits = better performance
   // Start with 3-5 qubits, max 8-10
   ```

2. **Simplify Geometries**
   ```javascript
   // Use lower polygon counts
   SphereGeometry(radius, 16, 16)  // Instead of (radius, 32, 32)
   ```

3. **Limit Particle Effects**
   ```javascript
   // Reduce or remove particle systems for Quest
   ```

4. **Lower Render Resolution**
   ```javascript
   renderer.setPixelRatio(1);  // Instead of window.devicePixelRatio
   ```

### Monitor Performance
```javascript
// Add FPS counter in VR
const stats = new Stats();
document.body.appendChild(stats.dom);
```

---

## 🎯 Expected Experience

### What You'll See in VR:

1. **3D Quantum Qubit Spheres**
   - Glowing spheres floating in space
   - Rotating orbital rings
   - State vector arrows

2. **Interactive Elements**
   - Blue laser pointer from controllers
   - Highlighted qubits when hovering
   - Visual feedback when gates applied

3. **Room Reference**
   - Grid floor
   - Glowing room outline
   - Info panel floating in space

4. **Quantum Effects**
   - Color changes on measurement
   - Pulsating animations
   - Rotation and orbital motion

### What You Can Do:

- ✓ Walk around qubits in 3D space
- ✓ Point and click to apply quantum gates
- ✓ See quantum state changes in real-time
- ✓ Experience quantum superposition visually
- ✓ Understand entanglement through spatial relationships

---

## 🔄 Quick Start Checklist

```
□ 1. Developer mode enabled on Quest (optional)
□ 2. Web server running on computer
     Command: python -m http.server 8080
□ 3. Computer IP address obtained
     Command: ipconfig
□ 4. Quest connected to same WiFi
□ 5. Quest browser opened
□ 6. URL entered: http://YOUR_IP:8080/qubit-vr.html
□ 7. "ENTER VR" button clicked
□ 8. WebXR permissions allowed
□ 9. Controllers working and tracked
□ 10. Qubits visible in VR space
```

---

## 📱 Testing Without Quest

### Browser Testing (Desktop)

Most modern browsers support WebXR for testing:

1. **Chrome/Edge** (Recommended for desktop testing)
   - Enable WebXR flag: `chrome://flags/#webxr-incubations`
   - Install extension: "WebXR API Emulator"

2. **Firefox**
   - About:config → `dom.vr.enabled` = true
   - Install: "WebXR Emulator Extension"

3. **Emulator Controls**
   - Drag to rotate view
   - Arrow keys to move
   - Click to simulate trigger

---

## 🚀 Next Steps & Enhancements

### Immediate Improvements:
1. Add more quantum gates via virtual menu
2. Implement hand tracking (Quest 2+)
3. Add spatial audio for gate operations
4. Create tutorial mode for VR

### Advanced Features:
1. Multiplayer mode (multiple users in same VR space)
2. Record and replay quantum circuits
3. Import/export quantum algorithms
4. Integration with real quantum computers

---

## 📚 Additional Resources

### WebXR Documentation
- **MDN WebXR Guide**: https://developer.mozilla.org/en-US/docs/Web/API/WebXR_Device_API
- **Three.js WebXR**: https://threejs.org/docs/#manual/en/introduction/How-to-create-VR-content
- **Oculus WebXR**: https://developer.oculus.com/webxr/

### Oculus Quest Development
- **Meta Developer Portal**: https://developer.oculus.com/
- **Quest Browser Info**: https://developer.oculus.com/documentation/web/browser-intro/

### Quantum Computing
- **Quantum Computing Basics**: https://quantum-computing.ibm.com/
- **Qiskit Textbook**: https://qiskit.org/textbook/

---

## 💡 Pro Tips

### For Best VR Experience:

1. **Room Setup**
   - Clear physical space around you
   - Set up Guardian boundary in Quest

2. **Lighting**
   - Good lighting helps controller tracking
   - Avoid direct sunlight on sensors

3. **Comfort**
   - Take breaks every 30 minutes
   - Adjust headset for comfort
   - Start with simple interactions

4. **Performance**
   - Close other apps on Quest
   - Keep Quest updated
   - Monitor battery level

### Development Tips:

1. **Use Quest Developer Mode**
   - Enable for better debugging
   - Access browser console
   - See performance metrics

2. **Test on Desktop First**
   - Faster iteration
   - Better debugging tools
   - Test logic before VR

3. **Responsive Design**
   - Code works in both desktop and VR
   - Keyboard fallback for testing
   - Progressive enhancement

---

## ❓ FAQ

**Q: Do I need a powerful computer?**
A: No! The Quest runs the code directly. Your computer just hosts the file.

**Q: Can I use WiFi hotspot from my phone?**
A: Yes! Connect Quest to phone hotspot, then access http://192.168.43.1:8080

**Q: Does this work on Quest 1?**
A: Yes! Works on Quest 1, 2, 3, and Pro.

**Q: Do I need internet?**
A: For local network: No (except to load Three.js CDN initially)
For online hosting: Yes

**Q: Can multiple people use it at once?**
A: Current version: No. Future version: Yes, with multiplayer support!

**Q: Is this the same as the regular qubit.html?**
A: qubit-vr.html is optimized for VR with controller support
qubit.html is for desktop with advanced features

**Q: Can I add AR mode?**
A: Yes! WebXR supports both VR and AR. Need to modify code for AR.

---

## 🎉 Conclusion

You now have everything needed to run the Quantum VR Simulator on your Oculus Quest! 

**Quick Command Reference:**
```bash
# Start server
python -m http.server 8080

# Find IP
ipconfig

# Access URL
http://YOUR_IP:8080/qubit-vr.html
```

**Need Help?**
- Check troubleshooting section above
- Review browser console for errors
- Test on desktop first

**Enjoy exploring quantum computing in VR! 🥽⚛️**
