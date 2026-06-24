PROJECT(uci C)

SET(CMAKE_INSTALL_PREFIX /)

IF(NOT LUA_CFLAGS)
	INCLUDE(FindPkgConfig)
	pkg_search_module(LUA lua5.1 lua-5.1)
ENDIF()

ADD_DEFINITIONS(-Os -Wall -Werror --std=gnu99 -g3 -I.. ${LUA_CFLAGS})
LINK_DIRECTORIES(${CMAKE_CURRENT_SOURCE_DIR}/..)

IF(APPLE)
  INCLUDE_DIRECTORIES(/opt/local/include)
  LINK_DIRECTORIES(/opt/local/lib)
  SET(CMAKE_SHARED_MODULE_CREATE_C_FLAGS "${CMAKE_SHARED_MODULE_CREATE_C_FLAGS} -undefined dynamic_lookup")
ENDIF()

IF(NOT LUAPATH)
	EXECUTE_PROCESS(
		COMMAND  lua -e "for k in string.gmatch(package.cpath .. \";\", \"([^;]+)/..so;\") do if k:sub(1,1) == \"/\" then print(k) break end end"
		OUTPUT_VARIABLE LUAPATH
		RESULT_VARIABLE LUA_CHECK_RES
		OUTPUT_STRIP_TRAILING_WHITESPACE
	)

	IF(NOT ${LUA_CHECK_RES} EQUAL 0 OR "${LUAPATH}" EQUAL "")
		MESSAGE(SEND_ERROR "Lua was not found on your system")
	ENDIF()
ENDIF()

ADD_LIBRARY(uci_lua MODULE uci.c)
SET_TARGET_PROPERTIES(uci_lua PROPERTIES
	OUTPUT_NAME uci
	PREFIX ""
)
TARGET_LINK_LIBRARIES(uci_lua uci dl)

# Only link against a shared Lua 5.1 library. Linking the static liblua.a
# would copy the whole Lua VM into the module. An unversioned liblua.so
# may belong to another Lua version, so the real file name of the library
# has to show Lua 5.1, like liblua.so.5.1.5 on OpenWrt.
FIND_LIBRARY(LUA_SHARED_LIBRARY
	NAMES
		liblua5.1${CMAKE_SHARED_LIBRARY_SUFFIX}
		liblua-5.1${CMAKE_SHARED_LIBRARY_SUFFIX}
		liblua${CMAKE_SHARED_LIBRARY_SUFFIX}
	HINTS ${LUA_LIBRARY_DIRS}
)
IF(LUA_SHARED_LIBRARY)
	GET_FILENAME_COMPONENT(LUA_SHARED_LIBRARY_FILE ${LUA_SHARED_LIBRARY} REALPATH)
	GET_FILENAME_COMPONENT(LUA_SHARED_LIBRARY_FILE ${LUA_SHARED_LIBRARY_FILE} NAME)
	IF(LUA_SHARED_LIBRARY_FILE MATCHES "5\\.1([^0-9]|$)")
		TARGET_LINK_LIBRARIES(uci_lua ${LUA_SHARED_LIBRARY})
	ENDIF()
ENDIF()

INSTALL(TARGETS uci_lua
	LIBRARY DESTINATION ${LUAPATH}
)
