# Preview Instructions (13 Feb 25)

1. clone master branch to your computer. 
  -I have not had success using a normal Git CLI tools. Had to install GitHub desktop Client and initialize connection using that
  * Open GH Client
  * Click Clone Repository
  * Click on DevBoyzteam/ShelfControl
  * Make sure your cloning location is where you want it to be

2. Run appropriate builds
  * Open Docker
  * Run the RELATIVE path to cd to the Docker Files ( ctrl + ` to open terminal in visual studio code )
  ` cd {path}\ShelfControl\contrib\container`
  * Run initial install of packages (see venv if comfortable)
  `docker compose run --rm inventree-server invoke update`

  * Initialize demo dataset
  `docker compose run --rm inventree-server invoke dev.setup-test -i`

  * Create Superuser for testing (not a permanent addition, after first commit this wont be necessary)
  `docker compose run inventree-server invoke superuser`
  * Follow instructions

  * Launch application
  `docker compose up -d`
  * open <a>http://inventree.localhost/</a>
  * When Finished 
  `docker compose down`

