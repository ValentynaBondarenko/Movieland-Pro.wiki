            (використовується в контролерах)
                          │
                          ▼
               +------------------------+
               |   GenreServiceImpl     |
               |------------------------|
               | + getAll()             |
               | + getById(Long)        |
               | + findByMovieId(id)    |
               +-----------+------------+
                           │
                           ▼
               +------------------------+
               |     GenreProvider      |  ← інтерфейс
               +------------------------+
                           ▲
                           │
               +------------------------+
               |   GenreCacheProxy      |  ← ПРОКСІ
               |------------------------|
               | + getAllGenres()       |
               | + getById(id)          |
               | + findByMovieId(id)    |
               | + refreshCache()       |
               +-----------+------------+
                           │
                           ▼
               +------------------------+
               |    GenreRepository     |  ← JPA-репозиторій
               +------------------------+



GenreServiceImpl
    └── depends on → GenreProvider
                      └── implemented by → GenreCacheProxy
                                               └── uses → GenreRepository
                                               └── has  → CacheProxy<Genre>