# The IDMC Vendor Portal for Secure Agent Updates
The tool will allow developers to access the IDMC Secure Agent directories through the GUI based on their credentials to allow different teams for adding / removing add-ons and drivers.

# IDMC-Vendor-Portal: Read Before Your Setup
  - USER_MANUAL.md --> End user manual
  - ARCHITECTURE.md --> Architecture Document
  - DEPLOYMENT.md --> Detail on how to deply the solution
  - dev-setup-mac.sh --> setup script for Linux / Mac
  - dev-setup-windows.ps1 --> setup script for Windows
  - after the script runs, it will echo instructions on how to run the servers


Notes: 
  - Make sure secrets (.pem) are created, and Google Authenticator is add to the end user Mobile.
  - Ports are allowed
  - 3 Servers will be running; Security[Python], Backend[Python], Frontend[HTML]
  - You can also run using Containers.
  - LLM Key is available
  - Firt time Admin user is set [one-time python script "seed_admin.py"]
  - **This is unsupported, as-is code**
    
    
