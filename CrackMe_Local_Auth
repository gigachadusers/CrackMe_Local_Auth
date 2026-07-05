#include <windows.h>
#include <wincrypt.h>
#include <iostream>
#include <string>
#include <vector>

#pragma comment(lib, "Crypt32.lib")

static uint32_t rotl(uint32_t x, int r)
{
    return (x << r) | (x >> (32 - r));
}

uint32_t HashString(const std::string& s)
{
    uint32_t h = 0xC001CAFE;

    for (char c : s)
    {
        h ^= (uint8_t)c;
        h = rotl(h, 7);
        h *= 0x45D9F3B;
        h ^= 0x7ED55D16;
    }

    return h;
}

uint32_t MachineSeed()
{
    char name[256];
    DWORD sz = sizeof(name);

    GetComputerNameA(name, &sz);

    DWORD serial = 0;
    GetVolumeInformationA(
        "C:\\",
        nullptr,
        0,
        &serial,
        nullptr,
        nullptr,
        nullptr,
        0);

    return HashString(name) ^ serial;
}

bool FakeCheck(const std::string& input)
{
    uint32_t h = HashString(input);

    return ((h & 0xFFF) == 0x123);
}

bool DecodeNoise()
{
    const char* fake = "QUJDREVGRw==";

    BYTE out[32];
    DWORD len = sizeof(out);

    return CryptStringToBinaryA(
        fake,
        0,
        CRYPT_STRING_BASE64,
        out,
        &len,
        nullptr,
        nullptr);
}

bool RealCheck(const std::string& user)
{
    uint32_t seed = MachineSeed();

    uint32_t state = HashString(user);

    state ^= rotl(seed, 5);
    state *= 0x9E3779B1;
    state ^= 0xDEADBEEF;
    state = rotl(state, 11);

    uint32_t target = 0xE4EAF7D2;

    return state == target;
}

int main()
{
    DecodeNoise();

    std::string input;

    std::cout << "Serial: ";
    std::getline(std::cin, input);

    FakeCheck(input);

    if (RealCheck(input))
    {
        MessageBoxA(
            nullptr,
            "Access Granted",
            "Success",
            MB_OK | MB_ICONINFORMATION);
    }
    else
    {
        MessageBoxA(
            nullptr,
            "Access Denied",
            "Failure",
            MB_OK | MB_ICONERROR);
    }

    return 0;
}
