Remove jQuery dependency and use atmosphere.js instead of jquery.atmosphere.js.

Improve _Install.groovy for better dependency resolution.

Improve message reliability by incorporating either @AtmosphereInterceptorService or @MeteorService(interceptors={...}).

Add methods for resource cleanup using a combination of Atmosphere interceptors and HttpEventListener.
