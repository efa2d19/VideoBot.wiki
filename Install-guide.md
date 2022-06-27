# 👋🏻 You need the guide? Here it is!

## Pre requirements

1. Python 3.10

    > If you want links / installation guide - it's down below

2. Two (2) hands 🤲

    > Just kiddin', they are neglectable 🐸 

## Installation

1. Python
    
    > If you have it already, just skip this part

   <details>
      <summary>
       How to install Python 3.10
       </summary>

   </br>

   * <details>
     <summary>
     Mac OS
     </summary>
     
     &nbsp;
    
     - Check that Brew is installed

       >If not, install it via command below
      
       ```
       /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
       ```

     - If Brew is installed, run this
 
       ```
       brew install python@3.10
       ```

      </details>

   * <details>
     <summary>
     Windows
     </summary>
    
     &nbsp;
    
     - If you have Chocolatey installed

       ```
       choco install python
       ```
       
     - And that if you don't

       > Open link below and click on the first one if the stable releases
       
       ```
       https://www.python.org/downloads/windows/
       ```

      </details>

    * <details>
      <summary>
      Debian based distros
      </summary>
    
      &nbsp;

      ```
      sudo apt update && sudo apt upgrade 
      ```

      ```
      sudo apt install wget build-essential libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev libffi-dev zlib1g-dev  
      ```

      ```
      wget https://www.python.org/ftp/python/3.10.2/Python-3.10.2.tgz 
      ```
    
      ```
      tar xzf Python-3.10.2.tgz
      ```
    
      ```
      cd Python-3.10.2
      ```
    
      ```
      ./configure --enable-optimizations 
      ```
    
      ```
      make altinstall
      ```

      </details>

    * <details>
      <summary>
      Ubuntu (duh)
      </summary>
    
      &nbsp;

      ```
      sudo add-apt-repository ppa:deadsnakes/ppa
      ```
    
      ```
      sudo apt update 
      ```
    
      ```
      sudo apt install python3.10
      ```
      
      </details>
      
    * <details>
      <summary>
      Arch/Manjaro
      </summary>
    
      &nbsp;

      ```
      sudo pacman -S python
      ```

      </details>

    * <details>
      <summary>
      Alpine
      </summary>
    
      &nbsp;

      ```
      apk add --no-cache -X http://dl-cdn.alpinelinux.org/alpine/edge/main python3
      ```

      </details>
    
</details>

2. Installing Python dependencies

   1. Open repository folder in terminal

      ```
      cd /path/to/repo/
      ```

   2. Make sure you have Pip installed

      >You can skip this, but if you want to...

      <details>
      <summary>
      How to check if Pip is installed?
      </summary>
      
      &nbsp;
    
      ```
      pip3 --version
      ```

      Output:
    
      ```
      pip 22.0.4 from /opt/homebrew/lib/python3.10/site-packages/pip (python 3.10)
      ```

      </details>

      <details>
      <summary>
      How to install Pip?
      </summary>
    
      &nbsp;
      
      ```
      python3 -m ensurepip
      ```    

      </details>


3. Install Poetry

    ```
    pip3 install poetry
    ```

    or

    ```
    python3 -m pip install poetry
    ```

4. Install dependencies

    ```
    poetry install
    ```

5. Set up .env config

   * Copy .env.example
   * Remove .example from it's name
   * Enter CLIENT_ID and CLIENT_SECRET   ([where to get them?](https://github.com/Drugsosos/VideoBot/wiki/How-to-create-Reddit-application%3F))
   * Change other settings if you want to

6. Run script 
   
   ```
   poetry run python main.py
   ```