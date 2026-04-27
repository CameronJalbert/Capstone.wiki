# Progress Report 5: Tailscale

## i) Proof of Work

Tailscale was configured to provide secure remote access to the system without exposing services directly to the public internet. The setup allows devices on the same tailnet to connect to the backend using a private IP address.

The backend includes logic to detect the Tailscale network interface and generate access links based on the assigned tailnet IP. This allows the system to dynamically support remote access while maintaining a local-first architecture.

Additional configuration ensures that requests originating from trusted network ranges are handled appropriately, supporting controlled access behavior within the system.

<img width="877" height="334" alt="image" src="https://github.com/user-attachments/assets/a1289a27-d453-43f2-8b27-b3df10587be2" />

- Access via desktop. 

<img width="2014" height="1110" alt="image" src="https://github.com/user-attachments/assets/ec078a7c-bea4-4c1a-bca0-7af3c44bea77" />


---

## ii) Relevance

Secure remote access was part of the original system design, with the goal of avoiding traditional port forwarding or exposing services to the public internet.

Tailscale provides a private, encrypted connection between devices, allowing the system to be accessed remotely while maintaining strong security and privacy. This aligns directly with the project's goal of keeping all services local and controlled.

---

## iii) Explanation / Details / Documentation

Tailscale was integrated as the primary method for remote access to the system. Instead of opening ports on the router, the system joins a private tailnet, allowing only authorized devices to connect.

The backend was configured to recognize Tailscale network addresses and generate access links that can be used for remote interaction. This allows features such as monitoring the camera feed or accessing the dashboard from outside the local network.

This approach significantly improves security by keeping services inaccessible to the public internet while still maintaining usability. All traffic is encrypted and limited to trusted devices within the tailnet.

While the integration was successfully configured and connected, the implementation primarily focuses on secure access and backend compatibility rather than extensive remote interaction testing. This still demonstrates a functional and secure remote access solution within the scope of the project.