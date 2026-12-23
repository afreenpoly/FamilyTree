# Family Tree

Build a family diagram from a single starting member. The React interface offers controls for parents, siblings and children, plus editing and deletion. The page renders the tree recursively and uses React Modal for the add form.

## Start the editor

Use Node.js and npm.

```sh
git clone https://github.com/afreenpoly/FamilyTree.git
cd FamilyTree
cd frontend
npm install
npm start
```

Open [localhost:3000](http://localhost:3000/), rename **New Member**, then add a child. [FamilyTree.js](frontend/src/FamilyTree.js) holds the relationships in React state. Reloading restores the starting tree.

## Try the Flask API separately

The editor currently runs independently of the Flask service. The API keeps its own list in memory, which resets on restart. From the repository root in a second terminal with Python 3 installed

```sh
cd backend
python3 -m venv .venv
. .venv/bin/activate
python -m pip install Flask Flask-Cors
python app.py
```

In another terminal, create one record and read it back.

```sh
curl -X POST http://127.0.0.1:5000/add_member -H 'Content-Type: application/json' -d '{"name":"Sam"}'
curl http://127.0.0.1:5000/get_family
```

Use fictional names. There is no authentication or persistent storage.
