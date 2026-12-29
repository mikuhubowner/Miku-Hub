if not game:IsLoaded() then
    game.Loaded:Wait()
end

local a = ""
local b = ""
local c = "https://raw.githubusercontent.com/mikuhubowner/Miku-Hub/main/Miku%20Hub"
local d = ""
local e = ""
local f = ""

local g = {

    [18687417158] = c,
}

local h = g[game.PlaceId] or f

if h == "" then
    warn("No script URL configured for PlaceId:", game.PlaceId)
    return
end

local success, result = pcall(function()
    return game:HttpGet(h)
end)

if not success then
    warn("Failed to download script:", result)
    return
end

if result == "" then
    warn("Downloaded script is empty.")
    return
end

local compileSuccess, compiled = pcall(loadstring, result)

if not compileSuccess or not compiled then
    warn("Script compilation failed:", compiled)
    return
end

local runSuccess, runError = pcall(compiled)

if not runSuccess then
    warn("Script execution failed:", runError)
end
