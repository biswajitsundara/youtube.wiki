Header component has three areas
* Left part -> contains hamburger menu, youtube logo
* Middle part -> contains search bar
* Right part -> profile avataar


## 1. Left Part
* Hamburger menu
* youtube logo

```js
      {/* 1. Left part */}
      <div className="flex col-span-1" name="header-left">
        <img
          className="h-10"
          src="https://upload.wikimedia.org/wikipedia/commons/thumb/b/b2/Hamburger_icon.svg/800px-Hamburger_icon.svg.png"
          alt="hamburger"
        />
        <img
          className="h-10 mx-5"
          src="https://upload.wikimedia.org/wikipedia/commons/thumb/e/e1/Logo_of_YouTube_%282015-2017%29.svg/2560px-Logo_of_YouTube_%282015-2017%29.svg.png"
          alt="logo"
        />
      </div>
```

## 2. Middle part
* The search bar
```js
<div className="col-span-10 flex justify-center" name="header-middle">
        <input
          type="text"
          className="p-2 w-1/2 px-10 rounded-l-full border border-gray-400"
          placeholder="Search"
        />
        <button className="p-2 px-4 border border-gray-400 text-white rounded-md rounded-r-full bg-gray-100">
          🔍
        </button>
      </div>
```

## 3. Right part
*  The profile icon
```js
{/* 3. Right part */}
      <div name="header-right">
        <img
          className="h-10"
          src="https://as1.ftcdn.net/jpg/02/59/39/46/1000_F_259394679_GGA8JJAEkukYJL9XXFH2JoC3nMguBPNH.jpg"
          alt="user"
        />
      </div>
```