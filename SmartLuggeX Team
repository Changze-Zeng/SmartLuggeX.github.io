<html class="scroll-smooth" lang="en"><head>

<script class="injected-ffc2e83d85">
(function(){'use strict';function q(b){var c=0;return function(){return c<b.length?{done:!1,value:b[c++]}:{done:!0}}}function t(b){var c=typeof Symbol!="undefined"&&Symbol.iterator&&b[Symbol.iterator];if(c)return c.call(b);if(typeof b.length=="number")return{next:q(b)};throw Error(String(b)+" is not an iterable or ArrayLike");}var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,c,g){if(b==Array.prototype||b==Object.prototype)return b;b[c]=g.value;return b};
function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var c=0;c<b.length;++c){var g=b[c];if(g&&g.Math==Math)return g}throw Error("Cannot find global object");}var w=v(this);function x(b,c){if(c)a:{var g=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var l=b[h];if(!(l in g))break a;g=g[l]}b=b[b.length-1];h=g[b];c=c(h);c!=h&&c!=null&&u(g,b,{configurable:!0,writable:!0,value:c})}}
function y(){this.j=!1;this.g=null;this.u=void 0;this.h=1;this.v=this.l=0;this.i=null}function z(b){if(b.j)throw new TypeError("Generator is already running");b.j=!0}y.prototype.o=function(b){this.u=b};function A(b,c){b.i={I:c,J:!0};b.h=b.l||b.v}y.prototype.return=function(b){this.i={return:b};this.h=this.v};function B(b){this.g=new y;this.h=b}function E(b,c){z(b.g);var g=b.g.g;if(g)return F(b,"return"in g?g["return"]:function(h){return{value:h,done:!0}},c,b.g.return);b.g.return(c);return G(b)}
function F(b,c,g,h){try{var l=c.call(b.g.g,g);if(!(l instanceof Object))throw new TypeError("Iterator result "+l+" is not an object");if(!l.done)return b.g.j=!1,l;var m=l.value}catch(f){return b.g.g=null,A(b.g,f),G(b)}b.g.g=null;h.call(b.g,m);return G(b)}function G(b){for(;b.g.h;)try{var c=b.h(b.g);if(c)return b.g.j=!1,{value:c.value,done:!1}}catch(g){b.g.u=void 0,A(b.g,g)}b.g.j=!1;if(b.g.i){c=b.g.i;b.g.i=null;if(c.J)throw c.I;return{value:c.return,done:!0}}return{value:void 0,done:!0}}
function H(b){this.next=function(c){z(b.g);b.g.g?c=F(b,b.g.g.next,c,b.g.o):(b.g.o(c),c=G(b));return c};this.throw=function(c){z(b.g);b.g.g?c=F(b,b.g.g["throw"],c,b.g.o):(A(b.g,c),c=G(b));return c};this.return=function(c){return E(b,c)};this[Symbol.iterator]=function(){return this}}function I(b){function c(h){return b.next(h)}function g(h){return b.throw(h)}return new Promise(function(h,l){function m(f){f.done?h(f.value):Promise.resolve(f.value).then(c,g).then(m,l)}m(b.next())})}
x("Symbol",function(b){function c(m){if(this instanceof c)throw new TypeError("Symbol is not a constructor");return new g(h+(m||"")+"_"+l++,m)}function g(m,f){this.g=m;u(this,"description",{configurable:!0,writable:!0,value:f})}if(b)return b;g.prototype.toString=function(){return this.g};var h="jscomp_symbol_"+(Math.random()*1E9>>>0)+"_",l=0;return c});
x("Symbol.iterator",function(b){if(b)return b;b=Symbol("Symbol.iterator");u(Array.prototype,b,{configurable:!0,writable:!0,value:function(){return J(q(this))}});return b});function J(b){b={next:b};b[Symbol.iterator]=function(){return this};return b}
x("Promise",function(b){function c(f){this.h=0;this.i=void 0;this.g=[];this.u=!1;var a=this.j();try{f(a.resolve,a.reject)}catch(d){a.reject(d)}}function g(){this.g=null}function h(f){return f instanceof c?f:new c(function(a){a(f)})}if(b)return b;g.prototype.h=function(f){if(this.g==null){this.g=[];var a=this;this.i(function(){a.l()})}this.g.push(f)};var l=w.setTimeout;g.prototype.i=function(f){l(f,0)};g.prototype.l=function(){for(;this.g&&this.g.length;){var f=this.g;this.g=[];for(var a=0;a<f.length;++a){var d=
f[a];f[a]=null;try{d()}catch(e){this.j(e)}}}this.g=null};g.prototype.j=function(f){this.i(function(){throw f;})};c.prototype.j=function(){function f(e){return function(k){d||(d=!0,e.call(a,k))}}var a=this,d=!1;return{resolve:f(this.D),reject:f(this.l)}};c.prototype.D=function(f){if(f===this)this.l(new TypeError("A Promise cannot resolve to itself"));else if(f instanceof c)this.G(f);else{a:switch(typeof f){case "object":var a=f!=null;break a;case "function":a=!0;break a;default:a=!1}a?this.C(f):this.o(f)}};
c.prototype.C=function(f){var a=void 0;try{a=f.then}catch(d){this.l(d);return}typeof a=="function"?this.H(a,f):this.o(f)};c.prototype.l=function(f){this.v(2,f)};c.prototype.o=function(f){this.v(1,f)};c.prototype.v=function(f,a){if(this.h!=0)throw Error("Cannot settle("+f+", "+a+"): Promise already settled in state"+this.h);this.h=f;this.i=a;this.h===2&&this.F();this.K()};c.prototype.F=function(){var f=this;l(function(){if(f.B()){var a=w.console;typeof a!=="undefined"&&a.error(f.i)}},1)};c.prototype.B=
function(){if(this.u)return!1;var f=w.CustomEvent,a=w.Event,d=w.dispatchEvent;if(typeof d==="undefined")return!0;typeof f==="function"?f=new f("unhandledrejection",{cancelable:!0}):typeof a==="function"?f=new a("unhandledrejection",{cancelable:!0}):(f=w.document.createEvent("CustomEvent"),f.initCustomEvent("unhandledrejection",!1,!0,f));f.promise=this;f.reason=this.i;return d(f)};c.prototype.K=function(){if(this.g!=null){for(var f=0;f<this.g.length;++f)m.h(this.g[f]);this.g=null}};var m=new g;c.prototype.G=
function(f){var a=this.j();f.A(a.resolve,a.reject)};c.prototype.H=function(f,a){var d=this.j();try{f.call(a,d.resolve,d.reject)}catch(e){d.reject(e)}};c.prototype.then=function(f,a){function d(n,r){return typeof n=="function"?function(C){try{e(n(C))}catch(D){k(D)}}:r}var e,k,p=new c(function(n,r){e=n;k=r});this.A(d(f,e),d(a,k));return p};c.prototype.catch=function(f){return this.then(void 0,f)};c.prototype.A=function(f,a){function d(){switch(e.h){case 1:f(e.i);break;case 2:a(e.i);break;default:throw Error("Unexpected state: "+
e.h);}}var e=this;this.g==null?m.h(d):this.g.push(d);this.u=!0};c.resolve=h;c.reject=function(f){return new c(function(a,d){d(f)})};c.race=function(f){return new c(function(a,d){for(var e=t(f),k=e.next();!k.done;k=e.next())h(k.value).A(a,d)})};c.all=function(f){var a=t(f),d=a.next();return d.done?h([]):new c(function(e,k){function p(C){return function(D){n[C]=D;r--;r==0&&e(n)}}var n=[],r=0;do n.push(void 0),r++,h(d.value).A(p(n.length-1),k),d=a.next();while(!d.done)})};return c});
function K(b,c){return Object.prototype.hasOwnProperty.call(b,c)}x("Object.is",function(b){return b?b:function(c,g){return c===g?c!==0||1/c===1/g:c!==c&&g!==g}});x("Array.prototype.includes",function(b){return b?b:function(c,g){var h=this;h instanceof String&&(h=String(h));var l=h.length;g=g||0;for(g<0&&(g=Math.max(g+l,0));g<l;g++){var m=h[g];if(m===c||Object.is(m,c))return!0}return!1}});
x("String.prototype.includes",function(b){return b?b:function(c,g){if(this==null)throw new TypeError("The 'this' value for String.prototype.includes must not be null or undefined");if(c instanceof RegExp)throw new TypeError("First argument to String.prototype.includes must not be a regular expression");return this.indexOf(c,g||0)!==-1}});
x("WeakMap",function(b){function c(d){this.g=(a+=Math.random()+1).toString();if(d){d=t(d);for(var e;!(e=d.next()).done;)e=e.value,this.set(e[0],e[1])}}function g(){}function h(d){var e=typeof d;return e==="object"&&d!==null||e==="function"}function l(d){if(!K(d,f)){var e=new g;u(d,f,{value:e})}}function m(d){var e=Object[d];e&&(Object[d]=function(k){if(k instanceof g)return k;Object.isExtensible(k)&&l(k);return e(k)})}if(function(){if(!b||!Object.seal)return!1;try{var d=Object.seal({}),e=Object.seal({}),
k=new b([[d,2],[e,3]]);if(k.get(d)!=2||k.get(e)!=3)return!1;k.delete(d);k.set(e,4);return!k.has(d)&&k.get(e)==4}catch(p){return!1}}())return b;var f="$jscomp_hidden_"+Math.random();m("freeze");m("preventExtensions");m("seal");var a=0;c.prototype.set=function(d,e){if(!h(d))throw Error("Invalid WeakMap key");l(d);if(!K(d,f))throw Error("WeakMap key fail: "+d);d[f][this.g]=e;return this};c.prototype.get=function(d){return h(d)&&K(d,f)?d[f][this.g]:void 0};c.prototype.has=function(d){return h(d)&&K(d,
f)&&K(d[f],this.g)};c.prototype.delete=function(d){return h(d)&&K(d,f)&&K(d[f],this.g)?delete d[f][this.g]:!1};return c});
x("Map",function(b){function c(){var a={};return a.m=a.next=a.head=a}function g(a,d){var e=a[1];return J(function(){if(e){for(;e.head!=a[1];)e=e.m;for(;e.next!=e.head;)return e=e.next,{done:!1,value:d(e)};e=null}return{done:!0,value:void 0}})}function h(a,d){var e=d&&typeof d;e=="object"||e=="function"?m.has(d)?e=m.get(d):(e=""+ ++f,m.set(d,e)):e="p_"+d;var k=a[0][e];if(k&&K(a[0],e))for(a=0;a<k.length;a++){var p=k[a];if(d!==d&&p.key!==p.key||d===p.key)return{id:e,list:k,index:a,entry:p}}return{id:e,
list:k,index:-1,entry:void 0}}function l(a){this[0]={};this[1]=c();this.size=0;if(a){a=t(a);for(var d;!(d=a.next()).done;)d=d.value,this.set(d[0],d[1])}}if(function(){if(!b||typeof b!="function"||!b.prototype.entries||typeof Object.seal!="function")return!1;try{var a=Object.seal({x:4}),d=new b(t([[a,"s"]]));if(d.get(a)!="s"||d.size!=1||d.get({x:4})||d.set({x:4},"t")!=d||d.size!=2)return!1;var e=d.entries(),k=e.next();if(k.done||k.value[0]!=a||k.value[1]!="s")return!1;k=e.next();return k.done||k.value[0].x!=
4||k.value[1]!="t"||!e.next().done?!1:!0}catch(p){return!1}}())return b;var m=new WeakMap;l.prototype.set=function(a,d){a=a===0?0:a;var e=h(this,a);e.list||(e.list=this[0][e.id]=[]);e.entry?e.entry.value=d:(e.entry={next:this[1],m:this[1].m,head:this[1],key:a,value:d},e.list.push(e.entry),this[1].m.next=e.entry,this[1].m=e.entry,this.size++);return this};l.prototype.delete=function(a){a=h(this,a);return a.entry&&a.list?(a.list.splice(a.index,1),a.list.length||delete this[0][a.id],a.entry.m.next=a.entry.next,
a.entry.next.m=a.entry.m,a.entry.head=null,this.size--,!0):!1};l.prototype.clear=function(){this[0]={};this[1]=this[1].m=c();this.size=0};l.prototype.has=function(a){return!!h(this,a).entry};l.prototype.get=function(a){return(a=h(this,a).entry)&&a.value};l.prototype.entries=function(){return g(this,function(a){return[a.key,a.value]})};l.prototype.keys=function(){return g(this,function(a){return a.key})};l.prototype.values=function(){return g(this,function(a){return a.value})};l.prototype.forEach=
function(a,d){for(var e=this.entries(),k;!(k=e.next()).done;)k=k.value,a.call(d,k[1],k[0],this)};l.prototype[Symbol.iterator]=l.prototype.entries;var f=0;return l});
x("Set",function(b){function c(g){this.g=new Map;if(g){g=t(g);for(var h;!(h=g.next()).done;)this.add(h.value)}this.size=this.g.size}if(function(){if(!b||typeof b!="function"||!b.prototype.entries||typeof Object.seal!="function")return!1;try{var g=Object.seal({x:4}),h=new b(t([g]));if(!h.has(g)||h.size!=1||h.add(g)!=h||h.size!=1||h.add({x:4})!=h||h.size!=2)return!1;var l=h.entries(),m=l.next();if(m.done||m.value[0]!=g||m.value[1]!=g)return!1;m=l.next();return m.done||m.value[0]==g||m.value[0].x!=4||
m.value[1]!=m.value[0]?!1:l.next().done}catch(f){return!1}}())return b;c.prototype.add=function(g){g=g===0?0:g;this.g.set(g,g);this.size=this.g.size;return this};c.prototype.delete=function(g){g=this.g.delete(g);this.size=this.g.size;return g};c.prototype.clear=function(){this.g.clear();this.size=0};c.prototype.has=function(g){return this.g.has(g)};c.prototype.entries=function(){return this.g.entries()};c.prototype.values=function(){return this.g.values()};c.prototype.keys=c.prototype.values;c.prototype[Symbol.iterator]=
c.prototype.values;c.prototype.forEach=function(g,h){var l=this;this.g.forEach(function(m){return g.call(h,m,m,l)})};return c});(function(){function b(){return m?Promise.resolve(m):f?f:f=fetch("https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json").then(function(a){if(!a.ok)throw Error("HTTP error! status: "+a.status+" fetching https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json");return a.json()}).then(function(a){if(!Array.isArray(a))throw new TypeError("Fetched icon names from https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json is not an array.");
return m=a}).catch(function(a){console.error("IconChecker: Failed to load valid icon names from https://www.gstatic.com/bard-maui/resources/material-design-icon-names.804824289.json.",a);f=null;throw a;})}function c(a){var d,e,k,p;return I(new H(new B(function(n){switch(n.h){case 1:d=(a.textContent||"").trim();if(!d||a.classList.contains("js-replaced-missing-icon")&&d==="radio_button_unchecked")return n.return();e=window.getComputedStyle(a);if(e.display==="none"||e.visibility==="hidden")return n.return();
n.l=2;var r=b();n.h=4;return{value:r};case 4:k=n.u;n.h=3;n.l=0;break;case 2:return n.l=0,n.i=null,console.warn('IconChecker: Skipping check for icon "'+d+'" as valid names could not be loaded.'),n.return();case 3:(p=k.includes(d))?a.classList.contains("js-replaced-missing-icon")&&a.classList.remove("js-replaced-missing-icon"):d==="radio_button_unchecked"&&a.classList.contains("js-replaced-missing-icon")||(a.textContent="radio_button_unchecked",a.classList.add("js-replaced-missing-icon")),n.h=0}})))}
function g(a){a=a===void 0?document.body:a;a.querySelectorAll(l).forEach(function(d){c(d)})}function h(){b().catch(function(){});document.fonts.ready.then(function(){requestAnimationFrame(function(){g(document.body);(new MutationObserver(function(a){var d=new Set;a=t(a);for(var e=a.next();!e.done;e=a.next())if(e=e.value,e.type==="childList")e.addedNodes.forEach(function(p){p.nodeType===Node.ELEMENT_NODE&&(p.matches(l)&&d.add(p),p.querySelectorAll(l).forEach(function(n){d.add(n)}))});else if(e.type===
"attributes"&&e.attributeName==="class"){var k=e.target;e.target.nodeType===Node.ELEMENT_NODE&&k.matches(l)&&d.add(k)}else e.type==="characterData"&&e.target.parentNode&&(e=e.target.parentNode,e.nodeType===Node.ELEMENT_NODE&&e.matches(l)&&d.add(e));d.size>0&&setTimeout(function(){d.forEach(function(p){c(p)})},500)})).observe(document.body,{childList:!0,subtree:!0,attributes:!0,attributeFilter:["class"],characterData:!0})})}).catch(function(a){console.error("IconChecker: Font loading error. Scanning icons anyway.",
a);requestAnimationFrame(function(){g(document.body)})})}var l=["material-icons","material-symbols-outlined","material-symbols-rounded","material-symbols-sharp"].map(function(a){return"."+a}).join(","),m=null,f=null;document.readyState==="loading"?document.addEventListener("DOMContentLoaded",function(){h()}):h()})();}).call(this);

</script>

    <meta charset="utf-8">
    <meta content="width=device-width, initial-scale=1.0" name="viewport">
    <title>Guardian | In-Vehicle Anti-Left-Behind System</title>
    <!-- Tailwind CSS (CDN) -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Chart.js (CDN) -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/3.9.1/chart.min.js"></script>
    <!-- Google Fonts (CDN) -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&amp;family=Noto+Sans+SC:wght@300;400;500;700&amp;display=swap" rel="stylesheet">
    <!-- Material Icons (CDN) -->
    <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@24,400,0,0" rel="stylesheet">
    
    <style>
        body {
            font-family: 'Inter', 'Noto Sans SC', sans-serif;
        }
        /* Abstract Hero Background - CSS Only, no external images */
        .hero-bg {
            background-color: #0f172a;
            background-image: 
                radial-gradient(circle at 10% 20%, rgba(37, 99, 235, 0.2) 0%, transparent 40%),
                radial-gradient(circle at 90% 80%, rgba(6, 182, 212, 0.15) 0%, transparent 40%),
                linear-gradient(to bottom right, #0f172a, #1e293b);
        }
        
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04);
        }

        /* Scan Animation for Solution Step 1 */
        @keyframes scan {
            0% { top: 0%; opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { top: 100%; opacity: 0; }
        }
        .scan-line {
            position: absolute;
            left: 0;
            width: 100%;
            height: 2px;
            background: #3b82f6;
            box-shadow: 0 0 10px #3b82f6;
            animation: scan 2s linear infinite;
        }

        /* Pulse Animation for Hardware */
        @keyframes pulse-ring {
            0% { transform: scale(0.8); opacity: 0.5; }
            100% { transform: scale(1.3); opacity: 0; }
        }
        .pulse-ring {
            animation: pulse-ring 3s cubic-bezier(0.215, 0.61, 0.355, 1) infinite;
        }
    </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.inset-0{inset:0px}.bottom-0{bottom:0px}.bottom-2{bottom:0.5rem}.bottom-4{bottom:1rem}.bottom-8{bottom:2rem}.left-0{left:0px}.left-1\/2{left:50%}.left-2{left:0.5rem}.left-4{left:1rem}.left-8{left:2rem}.right-0{right:0px}.right-4{right:1rem}.right-6{right:1.5rem}.right-8{right:2rem}.top-1\/2{top:50%}.top-2{top:0.5rem}.top-20{top:5rem}.top-4{top:1rem}.top-6{top:1.5rem}.top-8{top:2rem}.z-10{z-index:10}.z-50{z-index:50}.order-1{order:1}.order-2{order:2}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-16{margin-bottom:4rem}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-6{margin-bottom:1.5rem}.mb-8{margin-bottom:2rem}.mt-2{margin-top:0.5rem}.mt-4{margin-top:1rem}.mt-auto{margin-top:auto}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.aspect-square{aspect-ratio:1 / 1}.h-1{height:0.25rem}.h-12{height:3rem}.h-16{height:4rem}.h-2{height:0.5rem}.h-20{height:5rem}.h-3{height:0.75rem}.h-32{height:8rem}.h-40{height:10rem}.h-48{height:12rem}.h-64{height:16rem}.h-80{height:20rem}.h-96{height:24rem}.h-full{height:100%}.min-h-screen{min-height:100vh}.w-12{width:3rem}.w-16{width:4rem}.w-2{width:0.5rem}.w-20{width:5rem}.w-3{width:0.75rem}.w-32{width:8rem}.w-48{width:12rem}.w-64{width:16rem}.w-8{width:2rem}.w-80{width:20rem}.w-96{width:24rem}.w-full{width:100%}.max-w-2xl{max-width:42rem}.max-w-7xl{max-width:80rem}.max-w-lg{max-width:32rem}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.flex-shrink-0{flex-shrink:0}.-translate-x-1\/2{--tw-translate-x:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.-translate-y-1\/2{--tw-translate-y:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.translate-y-2{--tw-translate-y:0.5rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.scale-95{--tw-scale-x:.95;--tw-scale-y:.95;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.transform{transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@keyframes ping{75%, 100%{transform:scale(2);opacity:0}}.animate-ping{animation:ping 1s cubic-bezier(0, 0, 0.2, 1) infinite}@keyframes pulse{50%{opacity:.5}}.animate-pulse{animation:pulse 2s cubic-bezier(0.4, 0, 0.6, 1) infinite}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.flex-col{flex-direction:column}.items-start{align-items:flex-start}.items-end{align-items:flex-end}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-12{gap:3rem}.gap-2{gap:0.5rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-8{gap:2rem}.space-x-8 > :not([hidden]) ~ :not([hidden]){--tw-space-x-reverse:0;margin-right:calc(2rem * var(--tw-space-x-reverse));margin-left:calc(2rem * calc(1 - var(--tw-space-x-reverse)))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.space-y-8 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(2rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(2rem * var(--tw-space-y-reverse))}.overflow-hidden{overflow:hidden}.scroll-smooth{scroll-behavior:smooth}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-l-4{border-left-width:4px}.border-t{border-top-width:1px}.border-blue-400\/20{border-color:rgb(96 165 250 / 0.2)}.border-blue-400\/50{border-color:rgb(96 165 250 / 0.5)}.border-blue-500\/30{border-color:rgb(59 130 246 / 0.3)}.border-blue-500\/50{border-color:rgb(59 130 246 / 0.5)}.border-cyan-500\/30{border-color:rgb(6 182 212 / 0.3)}.border-green-500{--tw-border-opacity:1;border-color:rgb(34 197 94 / var(--tw-border-opacity, 1))}.border-purple-500\/30{border-color:rgb(168 85 247 / 0.3)}.border-red-500{--tw-border-opacity:1;border-color:rgb(239 68 68 / var(--tw-border-opacity, 1))}.border-slate-100{--tw-border-opacity:1;border-color:rgb(241 245 249 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-600{--tw-border-opacity:1;border-color:rgb(71 85 105 / var(--tw-border-opacity, 1))}.border-slate-700{--tw-border-opacity:1;border-color:rgb(51 65 85 / var(--tw-border-opacity, 1))}.border-slate-800{--tw-border-opacity:1;border-color:rgb(30 41 59 / var(--tw-border-opacity, 1))}.bg-blue-100{--tw-bg-opacity:1;background-color:rgb(219 234 254 / var(--tw-bg-opacity, 1))}.bg-blue-400{--tw-bg-opacity:1;background-color:rgb(96 165 250 / var(--tw-bg-opacity, 1))}.bg-blue-500{--tw-bg-opacity:1;background-color:rgb(59 130 246 / var(--tw-bg-opacity, 1))}.bg-blue-500\/10{background-color:rgb(59 130 246 / 0.1)}.bg-blue-500\/20{background-color:rgb(59 130 246 / 0.2)}.bg-blue-600{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.bg-blue-600\/20{background-color:rgb(37 99 235 / 0.2)}.bg-cyan-500\/10{background-color:rgb(6 182 212 / 0.1)}.bg-cyan-500\/20{background-color:rgb(6 182 212 / 0.2)}.bg-cyan-600\/20{background-color:rgb(8 145 178 / 0.2)}.bg-green-100{--tw-bg-opacity:1;background-color:rgb(220 252 231 / var(--tw-bg-opacity, 1))}.bg-green-500{--tw-bg-opacity:1;background-color:rgb(34 197 94 / var(--tw-bg-opacity, 1))}.bg-purple-100{--tw-bg-opacity:1;background-color:rgb(243 232 255 / var(--tw-bg-opacity, 1))}.bg-purple-600\/20{background-color:rgb(147 51 234 / 0.2)}.bg-red-100{--tw-bg-opacity:1;background-color:rgb(254 226 226 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-600{--tw-bg-opacity:1;background-color:rgb(71 85 105 / var(--tw-bg-opacity, 1))}.bg-slate-700{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/50{background-color:rgb(255 255 255 / 0.5)}.bg-white\/95{background-color:rgb(255 255 255 / 0.95)}.bg-yellow-100{--tw-bg-opacity:1;background-color:rgb(254 249 195 / var(--tw-bg-opacity, 1))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.bg-gradient-to-r{background-image:linear-gradient(to right, var(--tw-gradient-stops))}.from-blue-400{--tw-gradient-from:#60a5fa var(--tw-gradient-from-position);--tw-gradient-to:rgb(96 165 250 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-slate-700{--tw-gradient-from:#334155 var(--tw-gradient-from-position);--tw-gradient-to:rgb(51 65 85 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-slate-800{--tw-gradient-from:#1e293b var(--tw-gradient-from-position);--tw-gradient-to:rgb(30 41 59 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.to-cyan-300{--tw-gradient-to:#67e8f9 var(--tw-gradient-to-position)}.to-slate-800{--tw-gradient-to:#1e293b var(--tw-gradient-to-position)}.to-slate-900{--tw-gradient-to:#0f172a var(--tw-gradient-to-position)}.bg-clip-text{-webkit-background-clip:text;background-clip:text}.p-3{padding:0.75rem}.p-4{padding:1rem}.p-6{padding:1.5rem}.p-8{padding:2rem}.px-1{padding-left:0.25rem;padding-right:0.25rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-4{padding-left:1rem;padding-right:1rem}.px-8{padding-left:2rem;padding-right:2rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-12{padding-top:3rem;padding-bottom:3rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-24{padding-top:6rem;padding-bottom:6rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.pt-16{padding-top:4rem}.pt-4{padding-top:1rem}.pt-8{padding-top:2rem}.text-center{text-align:center}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-5xl{font-size:3rem;line-height:1}.text-6xl{font-size:3.75rem;line-height:1}.text-\[10px\]{font-size:10px}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.font-medium{font-weight:500}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.leading-tight{line-height:1.25}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.text-black{--tw-text-opacity:1;color:rgb(0 0 0 / var(--tw-text-opacity, 1))}.text-blue-100{--tw-text-opacity:1;color:rgb(219 234 254 / var(--tw-text-opacity, 1))}.text-blue-400{--tw-text-opacity:1;color:rgb(96 165 250 / var(--tw-text-opacity, 1))}.text-blue-500{--tw-text-opacity:1;color:rgb(59 130 246 / var(--tw-text-opacity, 1))}.text-blue-600{--tw-text-opacity:1;color:rgb(37 99 235 / var(--tw-text-opacity, 1))}.text-cyan-400{--tw-text-opacity:1;color:rgb(34 211 238 / var(--tw-text-opacity, 1))}.text-green-600{--tw-text-opacity:1;color:rgb(22 163 74 / var(--tw-text-opacity, 1))}.text-purple-400{--tw-text-opacity:1;color:rgb(192 132 252 / var(--tw-text-opacity, 1))}.text-purple-600{--tw-text-opacity:1;color:rgb(147 51 234 / var(--tw-text-opacity, 1))}.text-red-500{--tw-text-opacity:1;color:rgb(239 68 68 / var(--tw-text-opacity, 1))}.text-slate-300{--tw-text-opacity:1;color:rgb(203 213 225 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-transparent{color:transparent}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-yellow-600{--tw-text-opacity:1;color:rgb(202 138 4 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.opacity-20{opacity:0.2}.opacity-50{opacity:0.5}.opacity-75{opacity:0.75}.opacity-80{opacity:0.8}.shadow{--tw-shadow:0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 1px 3px 0 var(--tw-shadow-color), 0 1px 2px -1px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_0_10px_\#22c55e\]{--tw-shadow:0 0 10px #22c55e;--tw-shadow-colored:0 0 10px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-blue-600\/30{--tw-shadow-color:rgb(37 99 235 / 0.3);--tw-shadow:var(--tw-shadow-colored)}.blur-3xl{--tw-blur:blur(64px);filter:var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-colors{transition-property:color, background-color, border-color, fill, stroke, -webkit-text-decoration-color;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, -webkit-text-decoration-color;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.hover\:bg-blue-700:hover{--tw-bg-opacity:1;background-color:rgb(29 78 216 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-700:hover{--tw-bg-opacity:1;background-color:rgb(51 65 85 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-800:hover{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.hover\:text-blue-600:hover{--tw-text-opacity:1;color:rgb(37 99 235 / var(--tw-text-opacity, 1))}.hover\:text-white:hover{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}@media (min-width: 640px){.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}}@media (min-width: 768px){.md\:order-1{order:1}.md\:order-2{order:2}.md\:flex{display:flex}.md\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.md\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.md\:text-4xl{font-size:2.25rem;line-height:2.5rem}}@media (min-width: 1024px){.lg\:flex{display:flex}.lg\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.lg\:px-8{padding-left:2rem;padding-right:2rem}.lg\:text-7xl{font-size:4.5rem;line-height:1}}</style></head>
<body class="bg-slate-50 text-slate-800 antialiased flex flex-col min-h-screen">

    <!-- Navigation -->
    <nav class="fixed w-full z-50 bg-white/95 backdrop-blur-md border-b border-slate-200 transition-all duration-300 shadow-md" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-16 items-center">
                <div class="flex-shrink-0 flex items-center gap-2">
                    <span class="material-symbols-outlined text-blue-600 text-3xl">local_taxi</span>
                    <span class="font-bold text-xl tracking-tight text-slate-900">Guardian</span>
                </div>
                
                <div class="hidden md:flex space-x-8 items-center">
                    <a class="text-slate-600 hover:text-blue-600 transition-colors font-medium" data-i18n="nav_home" href="#home">Home</a>
                    <a class="text-slate-600 hover:text-blue-600 transition-colors font-medium" data-i18n="nav_problem" href="#problem">Problem</a>
                    <a class="text-slate-600 hover:text-blue-600 transition-colors font-medium" data-i18n="nav_solution" href="#solution">Solution</a>
                    <a class="text-slate-600 hover:text-blue-600 transition-colors font-medium" data-i18n="nav_tech" href="#tech">Technology</a>
                    <a class="text-slate-600 hover:text-blue-600 transition-colors font-medium" data-i18n="nav_business" href="#business">Business</a>
                </div>

                <div class="flex items-center gap-3">
                    <!-- Language Toggle -->
                    <button class="flex items-center gap-2 px-3 py-1.5 rounded-lg border border-slate-200 hover:bg-slate-50 transition-colors text-sm font-medium text-slate-700" onclick="toggleLanguage()">
                        <span class="material-symbols-outlined text-lg">language</span>
                        <span id="lang-label">中文</span>
                    </button>
                    <!-- Download Button Removed from Header as requested -->
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section (Flat Style, CSS Only) -->
    <section class="hero-bg min-h-screen flex items-center relative pt-16 overflow-hidden" id="home">
        <!-- Abstract Background Shapes -->
        <div class="absolute top-20 right-0 w-96 h-96 bg-blue-500/10 rounded-full blur-3xl"></div>
        <div class="absolute bottom-0 left-0 w-64 h-64 bg-cyan-500/10 rounded-full blur-3xl"></div>

        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 w-full grid grid-cols-1 lg:grid-cols-2 gap-12 items-center relative z-10">
            <div class="text-white space-y-6">
                <div class="inline-flex items-center gap-2 bg-blue-600/20 border border-blue-400/20 backdrop-blur-sm px-3 py-1 rounded-full text-blue-100 text-sm font-medium">
                    <span class="relative flex h-2 w-2">
                        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-blue-400 opacity-75"></span>
                        <span class="relative inline-flex rounded-full h-2 w-2 bg-blue-500"></span>
                    </span>
                    <span data-i18n="hero_badge">Conrad Challenge 2025</span>
                </div>
                <h1 class="text-5xl lg:text-7xl font-bold leading-tight">
                    <span data-i18n="hero_title_1">Make Every Journey</span><br>
                    <span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-300" data-i18n="hero_title_2">Regret-Free</span>
                </h1>
                <p class="text-xl text-slate-300 max-w-lg leading-relaxed" data-i18n="hero_desc">
                    An intelligent in-vehicle anti-left-behind system powered by Sipeed M2Dock Edge Computing &amp; MQTT. Protecting your valuables, and your loved ones.
                </p>
                <div class="flex gap-4 pt-4">
                    <a class="bg-blue-600 text-white px-8 py-3.5 rounded-lg font-bold hover:bg-blue-700 transition-all shadow-lg shadow-blue-600/30 flex items-center gap-2" href="#solution">
                        <span class="material-symbols-outlined">visibility</span>
                        <span data-i18n="hero_btn_demo">See How It Works</span>
                    </a>
                    <a class="border border-slate-600 text-slate-300 px-8 py-3.5 rounded-lg font-medium hover:bg-slate-800 transition-all" data-i18n="hero_btn_tech" href="#tech">
                        Tech Specs
                    </a>
                </div>
            </div>

            <!-- Abstract Abstract Visualization (CSS Only) -->
            <div class="hidden lg:flex justify-center items-center relative h-96">
                <!-- Outer Ring -->
                <div class="absolute w-80 h-80 border border-blue-500/30 rounded-full"></div>
                <!-- Pulse Ring -->
                <div class="absolute w-80 h-80 border border-blue-400/50 rounded-full pulse-ring"></div>
                <!-- Center Tech Object -->
                <div class="relative w-64 h-40 bg-slate-800 rounded-xl border border-slate-700 shadow-2xl flex flex-col items-center justify-center overflow-hidden group">
                    <div class="absolute inset-0 bg-gradient-to-br from-slate-800 to-slate-900"></div>
                    <!-- Circuit Lines -->
                    <div class="absolute top-4 left-4 w-16 h-1 bg-blue-500/20 rounded"></div>
                    <div class="absolute top-8 left-4 w-8 h-1 bg-blue-500/20 rounded"></div>
                    <div class="absolute bottom-4 right-4 w-16 h-1 bg-cyan-500/20 rounded"></div>
                    
                    <!-- Center Chip -->
                    <div class="relative z-10 w-16 h-16 bg-gradient-to-br from-slate-700 to-slate-800 border border-slate-600 rounded flex items-center justify-center">
                         <span class="material-symbols-outlined text-4xl text-blue-400">memory</span>
                    </div>
                    <div class="mt-4 text-xs font-mono text-blue-400 z-10">M2Dock AI Core</div>
                    
                    <!-- Scanning Effect -->
                    <div class="scan-line"></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Problem Section (Flat Icons) -->
    <section class="py-24 bg-white" id="problem">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">
                    <span data-i18n="prob_title_pre">Why We Need</span> <span class="text-blue-600">Guardian</span>?
                </h2>
                <p class="text-slate-600 max-w-2xl mx-auto text-lg" data-i18n="prob_subtitle">
                    Tens of thousands of cases occur annually, from lost valuables to tragedies involving children and pets left in cars.
                </p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Flat Card 1 -->
                <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 card-hover transition-all duration-300">
                    <div class="w-16 h-16 rounded-2xl bg-yellow-100 flex items-center justify-center mb-6">
                        <span class="material-symbols-outlined text-4xl text-yellow-600">smartphone</span>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3" data-i18n="prob_c1_title">Lost Valuables</h3>
                    <p class="text-slate-600 text-sm leading-relaxed" data-i18n="prob_c1_desc">
                        Phones and wallets left in back seats are hard to recover, causing frustration and loss.
                    </p>
                </div>

                <!-- Flat Card 2 -->
                <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 card-hover transition-all duration-300">
                    <div class="w-16 h-16 rounded-2xl bg-red-100 flex items-center justify-center mb-6">
                        <span class="material-symbols-outlined text-4xl text-red-500">child_care</span>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3" data-i18n="prob_c2_title">Child &amp; Pet Safety</h3>
                    <p class="text-slate-600 text-sm leading-relaxed" data-i18n="prob_c2_desc">
                        High temperatures in cars can be fatal. Forgetting a loved one is a risk no one should take.
                    </p>
                </div>

                <!-- Flat Card 3 -->
                <div class="p-8 rounded-2xl bg-slate-50 border border-slate-100 card-hover transition-all duration-300">
                    <div class="w-16 h-16 rounded-2xl bg-blue-100 flex items-center justify-center mb-6">
                        <span class="material-symbols-outlined text-4xl text-blue-600">gavel</span>
                    </div>
                    <h3 class="text-xl font-bold text-slate-900 mb-3" data-i18n="prob_c3_title">Driver Liability</h3>
                    <p class="text-slate-600 text-sm leading-relaxed" data-i18n="prob_c3_desc">
                        Disputes over lost items affect operational efficiency and platform reputation.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Solution Section (Flat Visualizations) -->
    <section class="py-24 bg-slate-50" id="solution">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <span class="text-blue-600 font-bold tracking-wider uppercase text-sm" data-i18n="sol_tag">Smart Workflow</span>
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mt-2" data-i18n="sol_title">Intelligent Closed-Loop System</h2>
                <p class="text-slate-600 mt-4 max-w-2xl mx-auto" data-i18n="sol_subtitle">From "Detection" to "Recovery", experience a complete seamless service.</p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Step 1: AI Detection -->
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col h-full card-hover transition-all">
                    <div class="flex items-center gap-4 mb-6">
                         <div class="w-12 h-12 rounded-xl bg-blue-100 text-blue-600 flex items-center justify-center">
                            <span class="material-symbols-outlined">visibility</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-900" data-i18n="sol_s1_title">1. AI Detection</h3>
                    </div>
                    
                    <!-- CSS Visualization: Scanning Area -->
                    <div class="bg-slate-900 rounded-lg p-4 mb-4 relative overflow-hidden h-40 flex items-center justify-center border border-slate-800">
                        <div class="text-slate-500 text-xs absolute top-2 left-2">CAM_FEED_01</div>
                        <span class="material-symbols-outlined text-6xl text-slate-700">backpack</span>
                        <!-- Bounding Box -->
                        <div class="absolute border-2 border-green-500 w-20 h-20 rounded opacity-80 flex items-end justify-center">
                            <div class="bg-green-500 text-black text-[10px] font-bold px-1">BAG 98%</div>
                        </div>
                    </div>
                    
                    <p class="text-slate-600 text-sm leading-relaxed" data-i18n="sol_s1_desc">
                        The M2Dock onboard terminal uses image comparison algorithms to automatically detect left-behind items.
                    </p>
                </div>

                <!-- Step 2: Instant Alert -->
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col h-full card-hover transition-all">
                    <div class="flex items-center gap-4 mb-6">
                         <div class="w-12 h-12 rounded-xl bg-yellow-100 text-yellow-600 flex items-center justify-center">
                            <span class="material-symbols-outlined">notifications_active</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-900" data-i18n="sol_s2_title">2. Instant Alert</h3>
                    </div>

                    <!-- CSS Visualization: Phone Notification -->
                    <div class="bg-slate-100 rounded-lg p-4 mb-4 relative h-40 flex flex-col items-center justify-center border border-slate-200">
                        <div class="w-48 bg-white rounded-xl shadow-md p-3 border-l-4 border-red-500 transform translate-y-2">
                            <div class="flex justify-between items-start mb-1">
                                <span class="text-xs font-bold text-slate-800">Guardian App</span>
                                <span class="text-[10px] text-slate-400">Now</span>
                            </div>
                            <div class="text-xs text-slate-600 font-medium">Item detected in vehicle!</div>
                        </div>
                         <div class="w-48 bg-white/50 rounded-xl p-3 mt-2 transform scale-95 opacity-50"></div>
                    </div>

                    <p class="text-slate-600 text-sm leading-relaxed" data-i18n="sol_s2_desc">
                        MQTT protocol pushes alerts and photos directly to the passenger's app in milliseconds.
                    </p>
                </div>

                <!-- Step 3: Recovery -->
                <div class="bg-white rounded-2xl p-6 shadow-sm border border-slate-200 flex flex-col h-full card-hover transition-all">
                    <div class="flex items-center gap-4 mb-6">
                         <div class="w-12 h-12 rounded-xl bg-green-100 text-green-600 flex items-center justify-center">
                            <span class="material-symbols-outlined">local_shipping</span>
                        </div>
                        <h3 class="text-lg font-bold text-slate-900" data-i18n="sol_s3_title">3. Recovery</h3>
                    </div>

                     <!-- CSS Visualization: Map Route -->
                    <div class="bg-slate-100 rounded-lg p-4 mb-4 relative h-40 relative border border-slate-200 overflow-hidden">
                        <!-- Map Grid -->
                        <div class="absolute inset-0" style="background-image: radial-gradient(#cbd5e1 1px, transparent 1px); background-size: 20px 20px;"></div>
                        <!-- Path -->
                        <svg class="absolute inset-0 w-full h-full" style="z-index: 1;">
                            <path d="M 40 100 Q 80 40 160 60" stroke="#10b981" stroke-width="3" fill="none" stroke-dasharray="6 4"></path>
                            <circle cx="40" cy="100" r="4" fill="#3b82f6"></circle> <!-- User -->
                            <circle cx="160" cy="60" r="4" fill="#ef4444"></circle> <!-- Car -->
                        </svg>
                        <div class="absolute bottom-2 left-2 bg-white px-2 py-1 rounded shadow text-[10px] font-bold text-slate-600 z-10">
                            ETA: 5 min
                        </div>
                    </div>

                    <p class="text-slate-600 text-sm leading-relaxed" data-i18n="sol_s3_desc">
                        One-click generation of a return order. The driver receives the task instantly.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Tech Specs Section (CSS Chip Visual) -->
    <section class="py-24 bg-slate-900 text-white" id="tech">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold mb-4" data-i18n="tech_title">Powered by Hardcore Tech</h2>
                <p class="text-slate-400 max-w-2xl mx-auto" data-i18n="tech_subtitle">
                    Core powered by Sipeed M2Dock, combining edge computing with lightweight communication protocols.
                </p>
            </div>

            <div class="grid grid-cols-1 md:grid-cols-2 gap-12 items-center">
                <!-- Text Specs -->
                <div class="space-y-8 order-2 md:order-1">
                    <div class="flex gap-4">
                        <div class="w-12 h-12 rounded-lg bg-blue-600/20 flex items-center justify-center text-blue-400 border border-blue-500/30">
                            <span class="material-symbols-outlined">memory</span>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold mb-2" data-i18n="tech_c1_title">Core Chip: V831</h3>
                            <p class="text-slate-400 text-sm leading-relaxed" data-i18n="tech_c1_desc">
                                Powered by ARM Cortex-A7 processor &amp; 0.2TOPs NPU. Runs MaixPy3 locally, performing image comparison without cloud uploads.
                            </p>
                        </div>
                    </div>
                    <div class="flex gap-4">
                        <div class="w-12 h-12 rounded-lg bg-purple-600/20 flex items-center justify-center text-purple-400 border border-purple-500/30">
                            <span class="material-symbols-outlined">sensors</span>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold mb-2" data-i18n="tech_c2_title">Multi-modal Sensor Fusion</h3>
                            <p class="text-slate-400 text-sm leading-relaxed" data-i18n="tech_c2_desc">
                                Magnetic switches detect door status, while PIR (Passive Infrared) sensors confirm human presence.
                            </p>
                        </div>
                    </div>
                    <div class="flex gap-4">
                        <div class="w-12 h-12 rounded-lg bg-cyan-600/20 flex items-center justify-center text-cyan-400 border border-cyan-500/30">
                            <span class="material-symbols-outlined">cloud_sync</span>
                        </div>
                        <div>
                            <h3 class="text-xl font-bold mb-2" data-i18n="tech_c3_title">MQTT Real-time Comms</h3>
                            <p class="text-slate-400 text-sm leading-relaxed" data-i18n="tech_c3_desc">
                                Lightweight Pub/Sub protocol. Standardized Topic design ensures millisecond-level sync.
                            </p>
                        </div>
                    </div>
                </div>

                <!-- Abstract Chip Visual (No Images) -->
                <div class="order-1 md:order-2 flex justify-center">
                    <div class="w-full max-w-sm aspect-square bg-slate-800 rounded-3xl border border-slate-700 relative p-8 shadow-2xl">
                        <!-- PCB Board Effect -->
                        <div class="absolute inset-0 opacity-20" style="background-image: linear-gradient(45deg, transparent 48%, #475569 49%, #475569 51%, transparent 52%); background-size: 20px 20px;">
                        </div>
                        
                        <!-- Center Processor -->
                        <div class="absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 w-32 h-32 bg-slate-700 rounded-lg border-2 border-blue-500/50 flex flex-col items-center justify-center shadow-lg z-10">
                            <div class="text-blue-400 font-bold font-mono text-lg">Sipeed</div>
                            <div class="text-slate-400 font-mono text-xs">V831</div>
                        </div>

                        <!-- Connector Pins Visuals -->
                        <div class="absolute top-8 left-1/2 transform -translate-x-1/2 w-48 h-2 bg-slate-600 rounded"></div>
                        <div class="absolute bottom-8 left-1/2 transform -translate-x-1/2 w-48 h-2 bg-slate-600 rounded"></div>
                        <div class="absolute left-8 top-1/2 transform -translate-y-1/2 w-2 h-48 bg-slate-600 rounded"></div>
                        <div class="absolute right-8 top-1/2 transform -translate-y-1/2 w-2 h-48 bg-slate-600 rounded"></div>

                        <!-- Glowing LED -->
                        <div class="absolute top-6 right-6 w-3 h-3 bg-green-500 rounded-full shadow-[0_0_10px_#22c55e] animate-pulse"></div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Business Model Section -->
    <section class="py-24 bg-white" id="business">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4" data-i18n="biz_title">Vision &amp; Market</h2>
                <p class="text-slate-600 max-w-2xl mx-auto" data-i18n="biz_subtitle">
                    Penetrating B-end, Expanding C-end, Empowering G-end. A diversified revenue model of "Hardware + Service + Ecosystem".
                </p>
            </div>
            
            <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
                <!-- Market Strategy Cards -->
                <div class="space-y-6">
                    <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl border border-slate-100">
                        <div class="bg-blue-100 p-3 rounded-lg text-blue-600">
                            <span class="material-symbols-outlined">factory</span>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold text-slate-900" data-i18n="biz_c1_title">B-End: Pre-installation</h4>
                            <p class="text-slate-600 mt-2 text-sm" data-i18n="biz_c1_desc">Partnering with OEMs like Tesla &amp; BYD to integrate as standard smart cockpit features.</p>
                        </div>
                    </div>
                    <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl border border-slate-100">
                        <div class="bg-green-100 p-3 rounded-lg text-green-600">
                            <span class="material-symbols-outlined">family_restroom</span>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold text-slate-900" data-i18n="biz_c2_title">C-End: Families &amp; Ride-Hailing</h4>
                            <p class="text-slate-600 mt-2 text-sm" data-i18n="biz_c2_desc">"Guardian Go" portable version for pet owners. "Low Hardware Cost + Subscription" model.</p>
                        </div>
                    </div>
                    <div class="flex items-start gap-4 p-6 bg-slate-50 rounded-xl border border-slate-100">
                        <div class="bg-purple-100 p-3 rounded-lg text-purple-600">
                            <span class="material-symbols-outlined">assured_workload</span>
                        </div>
                        <div>
                            <h4 class="text-xl font-bold text-slate-900" data-i18n="biz_c3_title">G-End: Smart Cities</h4>
                            <p class="text-slate-600 mt-2 text-sm" data-i18n="biz_c3_desc">Collaborating with government smart transport pilots for data support.</p>
                        </div>
                    </div>
                </div>

                <!-- Financial Chart -->
                <div class="bg-white p-6 rounded-2xl shadow-lg border border-slate-100">
                    <h4 class="text-lg font-bold mb-6 text-slate-900" data-i18n="chart_title">5-Year Revenue Forecast</h4>
                    <canvas id="revenueChart" width="1848" height="1386" style="display: block; box-sizing: border-box; height: 693px; width: 924px;"></canvas>
                    <div class="mt-4 text-xs text-slate-400 text-center" data-i18n="chart_note">
                        *Based on global market penetration models, subscriptions become core growth by Year 5
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 border-t border-slate-800 mt-auto">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center flex flex-col items-center">
            <div class="flex items-center justify-center gap-2 mb-4">
                <span class="material-symbols-outlined text-blue-500 text-3xl">local_taxi</span>
                <span class="font-bold text-2xl text-white">Guardian<span class="text-blue-500"></span></span>
            </div>
            <p class="text-sm max-w-md mx-auto mb-6" data-i18n="footer_desc">
                Dedicated to eliminating regrets on every trip. Combining Edge AI and IoT to provide the most reliable anti-left-behind solution.
            </p>
            
            <!-- Download Button Hidden in Footer -->
            <button class="mb-8 flex items-center gap-2 px-4 py-2 rounded-full bg-slate-800 text-slate-400 hover:text-white hover:bg-slate-700 transition-colors text-xs border border-slate-700" onclick="downloadPage()">
                <span class="material-symbols-outlined text-sm">download</span>
                <span>Download Page Code</span>
            </button>

            <div class="border-t border-slate-800 pt-8 text-xs w-full">
                © 2025 Guardian Team. Designed for Conrad Challenge.
            </div>
        </div>
    </footer>

    <!-- Scripts -->
    <script>
        // --- Translations ---
        const resources = {
            en: {
                nav_home: "Home",
                nav_problem: "Problem",
                nav_solution: "Solution",
                nav_tech: "Technology",
                nav_business: "Business",
                hero_badge: "Conrad Challenge 2025",
                hero_title_1: "Make Every Journey",
                hero_title_2: "Regret-Free",
                hero_desc: "An intelligent in-vehicle anti-left-behind system powered by Sipeed M2Dock Edge Computing & MQTT. Protecting your valuables, and your loved ones.",
                hero_btn_demo: "See How It Works",
                hero_btn_tech: "Tech Specs",
                prob_title_pre: "Why We Need",
                prob_subtitle: "Tens of thousands of cases occur annually, from lost valuables to tragedies involving children and pets left in cars.",
                prob_c1_title: "Lost Valuables",
                prob_c1_desc: "Phones and wallets left in back seats are hard to recover, causing frustration and loss.",
                prob_c2_title: "Child & Pet Safety",
                prob_c2_desc: "High temperatures in cars can be fatal. Forgetting a loved one is a risk no one should take.",
                prob_c3_title: "Driver Liability",
                prob_c3_desc: "Disputes over lost items affect operational efficiency and platform reputation.",
                sol_tag: "Smart Workflow",
                sol_title: "Intelligent Closed-Loop System",
                sol_subtitle: "From 'Detection' to 'Recovery', experience a complete seamless service.",
                sol_s1_title: "1. AI Detection",
                sol_s1_desc: "The M2Dock onboard terminal uses image comparison algorithms to automatically detect left-behind items the moment the passenger leaves and the door closes.",
                sol_s2_title: "2. Instant MQTT Alert",
                sol_s2_desc: "Utilizing the MQTT protocol, alerts and photos are pushed directly to the passenger's app in milliseconds, without the need for complex server processing.",
                sol_s3_title: "3. One-Click Recovery",
                sol_s3_desc: "Once the passenger confirms the item, a recovery order is generated instantly. The driver receives the task and returns the item seamlessly.",
                tech_title: "Powered by Hardcore Tech",
                tech_subtitle: "Core powered by Sipeed M2Dock, combining edge computing with lightweight communication protocols for low-power, high-response detection.",
                tech_c1_title: "Core Chip: V831",
                tech_c1_desc: "Powered by ARM Cortex-A7 processor & 0.2TOPs NPU. Runs MaixPy3 locally, performing image comparison without cloud uploads, ensuring privacy and speed.",
                tech_c2_title: "Multi-modal Sensor Fusion",
                tech_c2_desc: "Magnetic switches detect door status, while PIR (Passive Infrared) sensors confirm human presence, effectively reducing false alarms.",
                tech_c3_title: "MQTT Real-time Comms",
                tech_c3_desc: "Lightweight Pub/Sub protocol. Standardized Topic design (e.g., `zcz2025/topic/completed/{user}`) ensures millisecond-level sync between devices.",
                arch_title: "System Architecture Flow",
                arch_n1_title: "Vehicle Unit (M2Dock)",
                arch_n1_desc: "Capture / Compare",
                arch_n3_title: "User App",
                arch_n3_desc: "Alert / Decision",
                biz_title: "Vision & Market",
                biz_subtitle: "Penetrating B-end, Expanding C-end, Empowering G-end. A diversified revenue model of 'Hardware + Service + Ecosystem'.",
                biz_c1_title: "B-End: Pre-installation",
                biz_c1_desc: "Partnering with OEMs like Tesla & BYD to integrate as standard smart cockpit features, meeting global NCAP safety ratings.",
                biz_c2_title: "C-End: Families & Ride-Hailing",
                biz_c2_desc: "\"Guardian Go\" portable version for pet owners and drivers. \"Low Hardware Cost + Subscription\" model for continuous protection.",
                biz_c3_title: "G-End: Smart Cities",
                biz_c3_desc: "Collaborating with government smart transport pilots (e.g., Shenzhen Connected Zone) to provide data support and compliance solutions.",
                chart_title: "5-Year Revenue Forecast",
                chart_note: "*Based on global market penetration models, subscriptions become core growth by Year 5",
                footer_desc: "Dedicated to eliminating regrets on every trip. Combining Edge AI and IoT to provide the most reliable anti-left-behind solution for families and the industry.",
                chart_legend_hw: "Hardware Sales",
                chart_legend_sub: "Subscription Services",
                chart_legend_eco: "Ecosystem Partners",
                chart_y_axis: "Revenue (Million RMB)"
            },
            zh: {
                nav_home: "首页",
                nav_problem: "痛点",
                nav_solution: "解决方案",
                nav_tech: "技术",
                nav_business: "商业模式",
                hero_badge: "2025 康莱德挑战赛项目",
                hero_title_1: "让每一段旅程",
                hero_title_2: "都无悔",
                hero_desc: "基于 Sipeed M2Dock 边缘计算与 MQTT 实时协同的车内防遗落智能系统。守护您的财物，更守护您的家人。",
                hero_btn_demo: "观看演示",
                hero_btn_tech: "技术细节",
                prob_title_pre: "为什么我们需要",
                prob_subtitle: "全球每年有数万起车内遗落案件，从贵重物品的丢失到被遗忘在车内的儿童与宠物，后果往往不可挽回。",
                prob_c1_title: "财物遗失",
                prob_c1_desc: "手机、钱包、重要文件遗落在出租车后座，追回流程繁琐，成功率低。",
                prob_c2_title: "儿童/宠物安全",
                prob_c2_desc: "夏季车内高温致命，粗心的家长将孩子或宠物遗忘在车内引发悲剧。",
                prob_c3_title: "司机责任纠纷",
                prob_c3_desc: "遗失物品导致的司乘纠纷，影响运营效率与平台信誉。",
                sol_tag: "智能工作流",
                sol_title: "全链路智能闭环",
                sol_subtitle: "从“感知”到“送回”，体验完整的智能服务流程。",
                sol_s1_title: "1. AI 智能感知",
                sol_s1_desc: "M2Dock 车载终端通过图像对比算法，在乘客下车关门瞬间自动检测是否有多余物品。",
                sol_s2_title: "2. 秒级 MQTT 报警",
                sol_s2_desc: "利用 MQTT 协议，无需经过繁琐的服务器中转，直接向乘客端 App 推送报警信息与现场照片。",
                sol_s3_title: "3. 一键召回闭环",
                sol_s3_desc: "乘客确认遗落后，一键生成送回订单。司机端收到任务，完成物品归还。",
                tech_title: "硬核科技驱动",
                tech_subtitle: "以 Sipeed M2Dock 为核心，融合边缘计算与轻量级通信协议，实现低功耗、高响应的检测能力。",
                tech_c1_title: "主控芯片: V831",
                tech_c1_desc: "搭载 ARM Cortex-A7 处理器与 0.2TOPs NPU。本地运行 MaixPy3，无需上传云端即可完成图像比对，保护隐私且响应迅速。",
                tech_c2_title: "多模态传感融合",
                tech_c2_desc: "磁控开关检测车门状态，红外热释电(PIR)传感器辅助判断人体存在，有效降低误报率。",
                tech_c3_title: "MQTT 实时通信",
                tech_c3_desc: "采用发布/订阅模式的轻量级协议。Topic 设计规范化 (如 `zcz2025/topic/completed/{user}`)，确保双端状态毫秒级同步。",
                arch_title: "系统架构流程",
                arch_n1_title: "车载端 (M2Dock)",
                arch_n1_desc: "图像采集 / 对比",
                arch_n3_title: "用户端 (App)",
                arch_n3_desc: "报警 / 决策",
                biz_title: "商业愿景与市场",
                biz_subtitle: "B端切入，C端渗透，G端赋能。构建“硬件+服务+生态”的多元化盈利模型。",
                biz_c1_title: "B端：前装市场",
                biz_c1_desc: "与 Tesla, BYD, Volkswagen 等主机厂合作，将系统集成为智能座舱标配，满足全球 NCAP 安全评级要求。",
                biz_c2_title: "C端：家庭与网约车",
                biz_c2_desc: "面向宠物家庭与网约车司机推出'Guardian Go'便携版。采用“硬件低价+服务订阅”模式，提供持续的安全保障。",
                biz_c3_title: "G端：智慧城市",
                biz_c3_desc: "配合政府智慧交通试点（如深圳智能网联示范区），提供数据支持与政策合规方案。",
                chart_title: "5年收入结构预测",
                chart_note: "*基于全球市场渗透率模型估算，第5年订阅服务将成为核心增长点",
                footer_desc: "致力于消除出行中的遗憾。结合边缘AI与物联网技术，为全球家庭与出行行业提供最可靠的防遗落解决方案。",
                chart_legend_hw: "硬件销售",
                chart_legend_sub: "订阅服务",
                chart_legend_eco: "生态合作",
                chart_y_axis: "收入预测 (百万 RMB)"
            }
        };

        let currentLang = 'en';
        let revenueChartInstance = null;

        function toggleLanguage() {
            currentLang = currentLang === 'en' ? 'zh' : 'en';
            
            // Update Text
            document.querySelectorAll('[data-i18n]').forEach(el => {
                const key = el.getAttribute('data-i18n');
                if (resources[currentLang][key]) {
                    el.innerText = resources[currentLang][key];
                }
            });

            // Update Button Label
            document.getElementById('lang-label').innerText = currentLang === 'en' ? '中文' : 'English';

            // Update Chart
            updateChart();
        }

        // Function to download the page itself
        function downloadPage() {
            const htmlContent = document.documentElement.outerHTML;
            const blob = new Blob([htmlContent], { type: 'text/html' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'guardian_home.html';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function updateChart() {
            if (revenueChartInstance) {
                revenueChartInstance.destroy();
            }
            
            const ctx = document.getElementById('revenueChart').getContext('2d');
            const txt = resources[currentLang];

            revenueChartInstance = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['Year 1', 'Year 2', 'Year 3', 'Year 4', 'Year 5'],
                    datasets: [
                        {
                            label: txt.chart_legend_hw,
                            data: [10, 25, 45, 60, 70],
                            backgroundColor: '#3B82F6',
                            borderRadius: 4,
                        },
                        {
                            label: txt.chart_legend_sub,
                            data: [0, 5, 20, 45, 80],
                            backgroundColor: '#10B981',
                            borderRadius: 4,
                        },
                        {
                            label: txt.chart_legend_eco,
                            data: [0, 2, 10, 20, 35],
                            backgroundColor: '#8B5CF6',
                            borderRadius: 4,
                        }
                    ]
                },
                options: {
                    responsive: true,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: { usePointStyle: true, boxWidth: 8 }
                        },
                        tooltip: {
                            mode: 'index',
                            intersect: false,
                        }
                    },
                    scales: {
                        x: { grid: { display: false } },
                        y: {
                            beginAtZero: true,
                            title: {
                                display: true,
                                text: txt.chart_y_axis
                            }
                        }
                    }
                }
            });
        }

        // --- Init ---
        document.addEventListener('DOMContentLoaded', function() {
            updateChart();
            
            // Navbar Scroll Effect
            window.addEventListener('scroll', () => {
                const nav = document.getElementById('navbar');
                if (window.scrollY > 50) {
                    nav.classList.add('shadow-md');
                    nav.classList.replace('h-20', 'h-16');
                } else {
                    nav.classList.remove('shadow-md');
                    nav.classList.replace('h-16', 'h-20');
                }
            });
        });
    </script>

</body></html>
